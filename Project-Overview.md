# Overview

Capture audio from an INMP441 I2S MEMS microphone using an ESP32 as a free-running I2S-to-UART bridge, decoupling mic placement from the host, and receive it on a Raspberry Pi 4B through a custom Linux **line discipline**. The line discipline decodes the framed packets in the kernel (magic, sequence number, length, CRC-16, resync, zero-fill for lost packets) and returns clean 16 kHz, 16-bit mono PCM through `read()`. A later sprint exposes the same stream as a standard ALSA capture device, so existing Linux audio applications can use it with zero code changes, the same way a USB mic "just works" today.

```
INMP441 (I2S mic)
     | I2S
     v
ESP32 (I2S read, truncate to 16-bit, frame into packets, free-runs)
     | UART1 (dedicated, audio-only)
     v
CH341T USB-UART module
     | USB
     v
Raspberry Pi 4B
     |
     v
ch341 (mainline driver) -> /dev/ttyUSB0
     |
     v
inmp441 line discipline  (receive_buf2)
  packet parser: magic, seq, len, CRC-16, resync, zero-fill
     |
     v
kfifo ring buffer (queues PCM only while capturing)
     |
     +-----------------------+
     |                       |
     v                       v
read() by WAV-writer     ALSA capture PCM device
test tool                (Sprint 3)
```

The ESP32 onboard USB-UART bridge (UART0) stays wired separately for `idf.py monitor` logging only, independent of the audio path.

# Target Build System

Buildroot.

# Hardware Platform

Raspberry Pi 4B (4GB) as the Linux host/target.
Peripheral hardware: ESP32 dev board (I2S peripheral, free-running bridge), INMP441 I2S MEMS microphone breakout, and a dedicated CH341T USB-UART module.

# Peripheral Circuitry

<img width="938" height="589" alt="image" src="https://github.com/user-attachments/assets/385d77e4-2509-4b56-b5c7-86268a91d5fd" />

The CH341 TTL-UART module is plugged into the Raspberry Pi 4B.

# Open Source Projects Used

- `CH341T` in-kernel USB-serial driver (mainline Linux): handles the CH341T USB<->UART bridge; no custom USB driver is written.
- ESP-IDF (I2S driver APIs) for the ESP32 firmware.
- Unity test framework for unit-testing the packet parser logic. The parser is a kernel-independent C file, compiled into both the kernel module and the userspace tests.

# Previously Discussed Content

Directly based on the `aesdchar` assignment: a streaming producer/consumer driver with a ring buffer, a blocking `read()` using wait queues (plus `O_NONBLOCK` and `poll`), and `ioctl` usage. These patterns are reused here in a custom line discipline, where the producer is the tty `receive_buf2` callback and the consumer is `read()`, with a `kfifo` as the ring buffer between them.

Buildroot external kernel module packaging follows the pattern from the Buildroot assignments.

# New Content

Already discussed in class but not previously implemented: a streaming producer/consumer driver backed by a real external sensor data stream instead of synthetic test input.

Not yet discussed in class:

- ESP32 I2S firmware development (Sprint 1).
- A Linux **line discipline** (`tty_ldisc_ops`) that decodes a framed byte stream inside the kernel.
- Writing an ALSA `sound/` subsystem PCM capture driver (Sprint 3).

## Packet format

The ESP32 sends a continuous stream of self-describing packets. Each packet carries its own header, which the parser uses to resynchronise after corruption or loss.

```
 offset   0       1       2       3       4       5       6       7
        ┌───────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┐
 HEADER │  A5   │  5A   │  C3   │  3C   │ seq L │ seq H │ len L │ len H │
        └───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┘
        └────────── magic (4 B) ────────┘└─ seq (u16) ─┘└─ len (u16) ─┘
                                           8-byte header

 offset   8                                    8+len-1   8+len   9+len
        ┌─────────────────────────────────────┬─────────┬─────────┐
 BODY   │ payload: len bytes of 16-bit PCM    │ crc L   │ crc H   │
        └─────────────────────────────────────┴─────────┴─────────┘
                                               └─ crc (u16) ─┘
```

| Field | Size | Meaning |
|---|---|---|
| magic | 4 B | `A5 5A C3 3C`, marks a possible packet start |
| seq | 2 B | Increments by 1 per packet, wraps at 65535; used to detect lost packets |
| len | 2 B | Payload size in bytes (even, at most 1024) |
| payload | `len` B | 16-bit mono PCM samples |
| crc | 2 B | CRC-16/CCITT-FALSE (init `0xFFFF`, poly `0x1021`) over seq, len and payload |

All multi-byte fields are little-endian. A full packet is 8 + 1024 + 2 = 1034 bytes, carrying 512 samples (32 ms at 16 kHz).

## Parser behaviour

- Hunts for the magic, validates `len`, then verifies the CRC. Only then is the payload accepted.
- A false magic inside audio data fails the CRC, and the parser moves forward one byte, so the stream re-aligns by itself.
- If `seq` skips, whole packets went missing: the parser inserts zeros for the missing packets (up to a cap) so the audio keeps its timing, and counts them as lost.
- Counters: good frames, lost frames, CRC errors, bad lengths, resyncs, discarded bytes, sequence jumps.

## Kernel driver interface

| Item | Behaviour |
|---|---|
| Attach | Userspace opens the tty (e.g. `/dev/ttyUSB0`), sets raw 8N1 and the baud rate, then selects the discipline with `ioctl(fd, TIOCSETD)` using `N_DEVELOPMENT` (29). `ldattach` is not available in the Buildroot image, so the attach is done by the test tool itself. |
| `INMP_IOC_START` (ioctl 1) | Flushes the FIFO, resets the parser, and begins queueing PCM |
| `INMP_IOC_STOP` (ioctl 2) | Stops queueing; `read()` drains the remaining data, then returns 0 |
| `INMP_IOC_GET_STATS` (ioctl 3) | Returns the parser and overrun counters |
| `read()` | Blocks until PCM is queued (or `O_NONBLOCK` returns `-EAGAIN`); returns clean PCM, never framing bytes |
| `poll()` | Readable when PCM is queued; hang-up reported when the device disappears |

The parser always runs while the discipline is attached, so it stays in sync. Samples are only queued between START and STOP, so a recording never begins with stale audio.

The kfifo has a single producer (`receive_buf2`) and a single consumer (`read()`). If it fills, a whole chunk of samples is dropped and counted as an overrun, so the stream never goes out of phase.

## Test and debug tooling

- Userspace WAV-writer test tool: attaches the discipline, issues START, reads PCM until the user stops, drains the tail, and writes a WAV file.
- The same tool can run without the kernel parser (default mode), parsing the framed stream in userspace for comparison.
- Debug logging in `read()` (a hex preview of the first reads after START, then periodic progress lines), controlled by the `log_reads` and `log_every` module parameters.
- Unity unit tests for the parser, run in userspace against synthetic and captured streams.

## Planned: ALSA capture device (Sprint 3)

Register an ALSA card with a single mono capture PCM stream (16 kHz, S16_LE) that is fed by the same parser output, so `arecord` and PipeWire can record from the microphone.

# Shared Material

ESP32 I2S firmware will reuse content from my own prior personal project, [human-detector/Edge](https://github.com/shribi/human-detector/tree/main/Edge), as a reference/starting point for I2S read + UART framing logic.

# Source Code Organization

Buildroot repository will be hosted at https://github.com/shribi/aeld-final-project.

The kernel module (line discipline, parser and shared ioctl header) and the userspace test tool will be hosted in the same repository at https://github.com/shribi/aeld-final-project, as a Buildroot external package/rootfs overlay.

ESP32 firmware (I2S read + framing) is adapted from my personal project [human-detector/Edge](https://github.com/shribi/human-detector/tree/main/Edge) (used as reference/starting code, see Shared Material) rather than hosted as a new dedicated repository for this course.

# Group Overview

N/A. Individual project.

# Schedule Page

[Final-Project-Assignment-Schedule-Page-Tempate.md](./Final-Project-Assignment-Schedule-Page-Tempate.md)
