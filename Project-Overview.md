# Overview

# Goals and Motivation
Capture audio from an INMP441 I2S MEMS microphone using an ESP32 as a dumb I2S-to-UART bridge, and expose it on a Raspberry Pi 4B as a standard Linux `/dev/inmp441_pcm` character device via a custom kernel driver. Goal: apply the specialization's char-driver skills (ring buffer, blocking I/O, ioctl,
Buildroot packaging) to a real streaming-sensor pipeline, while deliberately avoiding scope that duplicates existing kernel functionality (USB core, tty).

```
INMP441 (I2S mic)
     | I2S
     v
ESP32 (RAW continuous PCM stream)
     |
     v
CP2102 USB-UART module
     |
     v
Raspberry Pi 4B
     |
     v
cp210x (mainline driver) -> /dev/ttyUSB0
     |
     v
Userspace relay daemon
     |
     v
write() -> /dev/inmp441_pcm  <-- custom char driver (ring buffer, ioctl, blocking read)
     |
     v
read() by WAV-writer test tool
```

ESP32 onboard USB-UART bridge (UART0) stays wired separately for `idf.py monitor` logging only, independent of the audio path.

# Target Build System

Buildroot.

# Hardware Platform

1. Raspberry Pi 4B as the Linux Target. 
2. ESP32 dev board.
3. INMP441 I2S MEMS microphone breakout.
4. A dedicated CP2102 USB-UART module.

# Open Source Projects Used

- `cp210x` in-kernel USB-serial driver (mainline Linux) — handles the CP2102 USB<->UART bridge; no custom USB driver is written.
- ESP-IDF (I2S driver APIs) for ESP32 firmware.
- Unity test framework (already used in course assignments) for unit-testing the userspace deframer/parser logic.

# Previously Discussed Content

Directly based on the `aesdchar` assignment: circular/ring buffer design, blocking `read()`/`write()` via wait queues, `.open`/`.release` refcounting, and `ioctl` usage are reused patterns from that assignment, applied here to a `/dev/inmp441_pcm` audio ring-buffer device instead of the text-command buffer.

Buildroot external kernel module packaging follows the pattern from the Buildroot assignments.

# New Content

Already discussed in class but not previously implemented: a streaming producer/consumer char driver with single-reader/single-writer enforcement and `poll()` support for event-driven blocking, backed by a real external sensor data stream instead of synthetic test input.

Not yet discussed in class: ESP32 I2S firmware development, and (stretch goal only) writing an ALSA `sound/` subsystem PCM capture driver (`hw_params`/`trigger`/`pointer` ops) backed by the same kernel ring buffer.

Baseline transport is a raw, unframed continuous PCM byte stream over tty/USB (no custom serial protocol); a sync+length framing scheme is listed as a post-baseline enhancement only, not required content.

# Shared Material
ESP32 I2S firmware will reuse/adapt content from my own prior personal project, [human-detector/Edge](https://github.com/shribi/human-detector/tree/main/Edge), as a reference/starting point for I2S read + UART framing logic rather than writing a new standalone firmware repo from scratch.

# Source Code Organization

Buildroot repository will be hosted at https://github.com/shribi/aeld-final-project.

`inmp441_pcm` kernel module and the userspace deframer daemon will be hosted in the same application repository at https://github.com/shribi/aeld-final-project, as a Buildroot external package/rootfs overlay.

ESP32 firmware (I2S read + framing) is adapted from my personal project [human-detector/Edge](https://github.com/shribi/human-detector/tree/main/Edge)
(used as reference) rather than hosted as a new dedicated repository for this course.

No additional repositories requested beyond the application repository above.

# Group Overview

N/A — individual project.

# Schedule Page

https://github.com/shribi/aeld-final-project/wiki/Final-Project-Assignment-Schedule
