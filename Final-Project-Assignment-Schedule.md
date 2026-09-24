This page is a template for final project related scheduling tasks

## Helpful markdown links:
[organizing-information-with-tables](https://help.github.com/en/articles/organizing-information-with-tables)

## Status Icons
Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue have up to date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

## Project Backlog
| Target Milestone | Status             | Owner            | Issue Link       |
| ---------------- | -------------      | ---------------- | ---------------- |
| Sprint 1     | :x:  | Shribi              | [[ESP32 firmware: I2S read + raw 16-bit PCM stream over dedicated UART](https://github.com/shribi/aeld-final-project/issues/1)](https://github.com/shribi/aeld-final-project/issues/1) |
| Sprint 1     | :x:  | Shribi              | [Wire CP2102 module to RPi4, confirm cp210x binds /dev/ttyUSB0](https://github.com/shribi/aeld-final-project/issues/2) |
| Sprint 1     | :x:  | Shribi              | [Userspace test harness: raw capture from /dev/ttyUSB0, sanity-check sample rate/values]((https://github.com/shribi/aeld-final-project/issues/3) |
| Sprint 2     | :x:  | Shribi              | [Userspace relay daemon: /dev/ttyUSB0 -> /dev/inmp441_pcm passthrough](https://github.com/shribi/aeld-final-project/issues/4) |
| Sprint 2     | :x:  | Shribi              | [inmp441_pcm.ko: ring buffer, open/release with single-reader/writer enforcement](https://github.com/shribi/aeld-final-project/issues/5) |
| Sprint 2     | :x:  | Shribi              | [inmp441_pcm.ko: blocking read/write via wait queue, copy_to/from_user](https://github.com/shribi/aeld-final-project/issues/6) |
| Sprint 2     | :x:  | Shribi              | [inmp441_pcm.ko: ioctl (START/STOP/GET_STATE/GET_STATS) and poll support](https://github.com/shribi/aeld-final-project/issues/7) |
| Sprint 2     | :x:  | Shribi              | [Package inmp441_pcm.ko as Buildroot external kernel module, boot on RPi4](https://github.com/shribi/aeld-final-project/issues/8) |
| Sprint 2     | :x:  | Shribi              | [WAV-writer test tool: read /dev/inmp441_pcm, validate clean recorded audio](https://github.com/shribi/aeld-final-project/issues/9) |
| Sprint 2     | :x:  | Shribi              | [Enhancement: sync+length framing, parser + resync, Unity tests, dropped-frame stats](https://github.com/shribi/aeld-final-project/issues/10) |
| Sprint 3     | :x:  | Shribi              | [Stretch: ALSA PCM ops (hw_params/prepare/trigger/pointer) backed by ring buffer](https://github.com/shribi/aeld-final-project/issues/11) |
| Sprint 3     | :x:  | Shribi              | [Stretch: register capture-only ALSA PCM device, validate with arecord/aplay -l](https://github.com/shribi/aeld-final-project/issues/12) |
| Sprint 3     | :x:  | Shribi              | [Stretch: ALSA lifecycle/error handling (disconnect, start/stop races)](https://github.com/shribi/aeld-final-project/issues/13) |