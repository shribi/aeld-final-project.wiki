# Overview

Capture audio from an INMP441 I2S MEMS microphone using an ESP32 as a free-running I2S-to-UART bridge, decoupling mic placement from the host, and expose it on a Raspberry Pi 4B as a standard ALSA capture device via a custom kernel driver, so any existing Linux audio application can use it with zero code changes, the same way a USB mic "just works" today. 

```
INMP441 (I2S mic)
     | I2S
     v
ESP32 (I2S read, truncate to 16-bit, RAW continuous PCM stream, free-runs)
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
line discipline receive buffer
                  |
      +-----------+-----------+
      |                       |
      v                       v                          
read() by WAV-writer      ALSA capture PCM device (Sprint 3) 
test tool                
```

ESP32 onboard USB-UART bridge (UART0) stays wired separately for `idf.py monitor` logging only, independent of the audio path.

# Target Build System

Buildroot.

# Hardware Platform

Raspberry Pi 4B (4GB) as the Linux host/target. 
Peripheral hardware: ESP32 dev board (I2S peripheral, free-running bridge), INMP441 I2S MEMS microphone breakout, and a dedicated CH341T USB-UART module.

# Peripheral Circuitry

<img width="938" height="589" alt="image" src="https://github.com/user-attachments/assets/385d77e4-2509-4b56-b5c7-86268a91d5fd" />

The CH341 TTL-UART moudule to be plugged int to Raspberry Pi 4 B.

# Open Source Projects Used

- `CH341T` in-kernel USB-serial driver (mainline Linux) — handles the CH341T USB<->UART bridge; no custom USB driver is written.
- ESP-IDF (I2S driver APIs) for ESP32 firmware.
- Unity test framework for unit-testing the userspace deframer/parser logic.

# Previously Discussed Content

Directly based on the `aesdchar` assignment: circular ring buffer design, blocking `read()`/`write()` via wait queues, `.open`/`.release` refcounting, and `ioctl` usage are reused patterns from that assignment, applied here to a custom driver implemented with line discipline, which using kfifo ring-buffer which parses the custom formatted audio packets.
Buildroot external kernel module packaging follows the pattern from the Buildroot assignments.

# New Content

Already discussed in class but not previously implemented: a streaming producer/consumer char driver backed by a real external sensor data stream instead of synthetic test input.

Not yet discussed in class: ESP32 I2S firmware development (Sprint 1), and writing an ALSA `sound/` subsystem PCM capture driver. Baseline transport is a raw, unframed continuous PCM byte stream over tty/USB.

Each packet contains its own packet header which is used for proper management of data in the deframer.

Header of the packet:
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

# Shared Material

ESP32 I2S firmware will reuse content from my own prior personal project, [human-detector/Edge](https://github.com/shribi/human-detector/tree/main/Edge),
as a reference/starting point for I2S read + UART framing logic.

# Source Code Organization

Buildroot repository will be hosted at https://github.com/shribi/aeld-final-project.

kernel module and the userspace deframer daemon will be hosted in the same application repository at https://github.com/shribi/aeld-final-project, as a Buildroot external package/rootfs overlay.

ESP32 firmware (I2S read + framing) is adapted from my personal project [human-detector/Edge](https://github.com/shribi/human-detector/tree/main/Edge)
(used as reference/starting code — see Shared Material) rather than hosted as a new dedicated repository for this course.

# Group Overview

N/A — individual project.

# Schedule Page
[Final-Project-Assignment-Schedule-Page-Tempate.md](./Final-Project-Assignment-Schedule-Page-Tempate.md)
