# A18 Pro series

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | MacBook Neo<br>`j700` T8140 |
|---|---|
| Boot to desktop (default cmdline) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| On the 27.2 stub (stub + system firmware upgraded) | [⚠️](https://github.com/aurora-silicon/aurora-installer/pull/238) |
| Internal display + brightness | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| External display (USB-C/TB/HDMI) | ⬜ |
| External displays at Apple's maximum count for the chip (2 / 3 / 4 / 5 / 8 at once) | ⬜ |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ |
| GPU full clocks + GL/Vulkan | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ⬜ |
| Speakers (speakerguardd v2) | ⬜ |
| Headphone jack | ⬜ |
| Microphones (HQ default, LP hidden) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Mic hardware disconnect on lid close (capture recovers on open) | ⬜ |
| Camera | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Wi-Fi | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Wi-Fi 6 GHz band (Wi-Fi 6E / 7) | ⬜ |
| Bluetooth | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Keyboard, trackpad, Force Touch | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Touch ID (built-in, or Magic Keyboard with Touch ID on desktops) | ⬜ |
| Touch ID disabled while the lid is closed (clamshell; re-enabled on open) | ⬜ |
| Secure Enclave: mailbox, secure storage, TRNG | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| SMC battery + charging (incl. charge limit) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| USB-C power delivery: charge from any USB-C port, fast charge, power to devices | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| CPU idle states (deep idle, residency) | ⬜ |
| CPU performance counters (perf on every core type) | ⬜ |
| Sleep (s2idle) + wake | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-s2idle.log) |
| Deep sleep (SoC off) + wake | ⬜ |
| Reboot, power off, watchdog | ⬜ |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ |
| Neural Engine | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| AV1 hardware decode (M3 / A18 Pro and later) | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| JPEG encode + decode (hardware) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| ProRes encode + decode (hardware) | [✅](https://github.com/aurora-silicon/linux/issues/4094) |
| Hardware scaler / colour converter (M2M) | [⚠️](https://github.com/aurora-silicon/linux/issues/4318) |
| USB-C data, USB4/Thunderbolt | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Camera privacy indicator LED | ⬜ |
| Hardware AES crypto engine (apple-aes) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| NFC (Stockholm SPMI) | ➖ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Geekbench 6 CPU (single / multi) | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ |

16 of 46 applicable cells working (1 not applicable).

## Not working / partial

- ⚠️ **j700** On the 27.2 stub (stub + system firmware upgraded): stub + system fw 26.6.2; revive pending (DFU host role fix) (https://github.com/aurora-silicon/aurora-installer/pull/238)
- ⚠️ **j700** CPU frequency scaling (all clusters reach max, idle down): 1-core load: E reaches 2424/2424 MHz; P reaches 3756 of 4044 MHz (93%); both drop at idle (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 encode 55.6 dB; HEVC encode not scored here; MCTF node present, not checked (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** JPEG encode + decode (hardware): hardware JPEG encode works (640x360); both apple-jpeg nodes are encoders, no decode node (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** Hardware scaler / colour converter (M2M): EDGE re-test: hardware downscale correct (40.2 dB vs lanczos, v4l2video14convert works); generic v4l2convert grabs apple-ave-mctf (linux#4318) (https://github.com/aurora-silicon/linux/issues/4318)
- ⚠️ **j700** AOP sensors (ambient light / TrueTone, lid angle, accel/gyro): ALS lux live; no accel/gyro/lid-angle devices exposed (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)

