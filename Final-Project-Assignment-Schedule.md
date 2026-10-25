This page is a template for final project related scheduling tasks

## Status Icons

Please use these status icons for the status column:

:x: Not started (Issue should include DoD)

:heavy_check_mark: Complete (Issue should contain detail about implementation, DoD in description should be up to date)

:heavy_plus_sign: In Progress (Issue have up to date DoD, should contain detail about status)

:red_circle: Blocked (Issue should include DoD and contain link to blocker)

## Project Backlog

| Target Milestone | Status | Owner | Issue Link                                                                                                                                      |
| ---------------- | ------ | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Sprint 1         | :heavy_check_mark:    | Shri  | [ESP32 firmware: I2S read + raw 16-bit PCM stream over dedicated UART](https://github.com/shribi/aeld-final-project/issues/1)                   |
| Sprint 1         | :heavy_check_mark:    | Shri  | [Wire CH341T module to RPi4, confirm ch341 binds /dev/ttyUSB0](https://github.com/shribi/aeld-final-project/issues/2)                           |
| Sprint 1         | :heavy_check_mark:    | Shri  | [Userspace test harness: raw capture from /dev/ttyUSB0, sanity-check sample rate/values](https://github.com/shribi/aeld-final-project/issues/3) |
| Sprint 2         | :heavy_check_mark:    | Shri  | [inmp-module.ko: open/release and receiver capable to receive from the USB driver using line discipline.](https://github.com/shribi/aeld-final-project/issues/5)        |
| Sprint 2         | :heavy_check_mark:    | Shri  | [Package inmp441_pcm.ko as Buildroot external kernel module, boot on RPi4](https://github.com/shribi/aeld-final-project/issues/7)               |
| Sprint 2         | :heavy_check_mark:    | Shri  | [WAV-writer test tool: read /dev/inmp441_pcm, validate clean recorded audio](https://github.com/shribi/aeld-final-project/issues/8)             |
| Sprint 3         | :x:    | Shri  | [ALSA PCM ops (hw_params/prepare/trigger/pointer) backed by ring buffer](https://github.com/shribi/aeld-final-project/issues/9)                 |
| Sprint 3         | :x:    | Shri  | [Register capture-only ALSA PCM device, validate with arecord/aplay -l](https://github.com/shribi/aeld-final-project/issues/10)                 |
