# A18 Pro series

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | MacBook Neo<br>`j700` T8140 |
|---|---|
| Boot to desktop (default cmdline, 27.2 stub) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Internal display + brightness | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) | ⬜ |
| Variable refresh rate (VRR / adaptive sync) | ⬜ |
| HDR (internal XDR panel) | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ |
| GPU full clocks + GL/Vulkan | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Speakers (speakerguardd v2) | ⬜ |
| Headphone jack | ⬜ |
| Microphones (HQ default, LP hidden) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Camera | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Wi-Fi | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Bluetooth | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Keyboard, trackpad, Force Touch | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Touch ID / SEP | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| SMC battery + charging (incl. charge limit) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Sleep (s2idle) + wake | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-s2idle.log) |
| Deep sleep (SoC off) + wake | ⬜ |
| Neural Engine | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| JPEG encode + decode (hardware) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| ProRes encode + decode (hardware) | [✅](https://github.com/aurora-silicon/linux/issues/4094) |
| Hardware scaler / colour converter (M2M) | [⚠️](https://github.com/aurora-silicon/linux/issues/4102) |
| USB-C data, USB4/Thunderbolt | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| HDMI-CEC (/dev/cec0) | ➖ |
| SDXC card reader (PCIe GL9755) | ⬜ |
| Wired Ethernet (1GbE / 10GbE) | ➖ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Keyboard backlight | ⬜ |
| Camera privacy indicator LED | ⬜ |
| Hardware AES crypto engine (apple-aes) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| NFC (Stockholm SPMI) | ➖ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log) |
| Geekbench 6 CPU (single / multi) | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ |

16 of 36 applicable cells working (3 not applicable).

## Not working / partial

- ⚠️ **j700** CPU frequency scaling (all clusters reach max, idle down): 1-core load: E reaches 2424/2424 MHz; P reaches 3756 of 4044 MHz (93%); both drop at idle (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 encode 55.6 dB; HEVC encode not scored here; MCTF node present, not checked (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** JPEG encode + decode (hardware): hardware JPEG encode works (640x360); both apple-jpeg nodes are encoders, no decode node (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** Hardware scaler / colour converter (M2M): converts but ignores the CAPTURE size; scaling is linux#4165 (https://github.com/aurora-silicon/linux/issues/4102)
- ⚠️ **j700** AOP sensors (ambient light / TrueTone, lid angle, accel/gyro): ALS lux live; no accel/gyro/lid-angle devices exposed (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)

