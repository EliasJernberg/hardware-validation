# Tracked features

[Back to the board](README.md)

Every feature the board tracks, and which series it applies to. A series only shows the features its Macs have (for example the OLED touchscreen exists only on the M5 Pro OLED MacBook Pros). Cells: working / applicable Macs in that series.

| Feature | id | [M1](Series/M1.md) | [M2](Series/M2.md) | [M3](Series/M3.md) | [M4](Series/M4.md) | [M5](Series/M5.md) | [M6](Series/M6.md) | [A18 Pro](Series/A18-Pro.md) |
|---|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | `boot` | 0/11 | 2/12 | 4/12 | 4/12 | 1/14 | 0/3 | 1/1 |
| On the 27.2 stub (stub + system firmware upgraded) | `stub-272` | 0/11 | 2/12 | 1/12 | 1/12 | 1/14 | 0/3 | 0/1 |
| Internal display + brightness | `display` | 0/11 | 1/12 | 4/12 | 3/12 | 1/14 | 0/3 | 1/1 |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) (only j316s, j314s, j314c, j316c, j414s, j414c, j416s, j416c, j504, j514s, j516s, j514c, j516c, j514m, j516m, j616s, j604, j614s, j614c, j616c, k114s, j704, j714s, j714c, j716s, j716c, k114c, k116s, k116c) | `refresh` | 0/4 | 0/4 | 0/7 | 1/5 | 0/9 |  |  |
| Variable refresh rate (VRR / adaptive sync) (only j316s, j314s, j314c, j316c, j414s, j414c, j416s, j416c, j504, j514s, j516s, j514c, j516c, j514m, j516m, j616s, j604, j614s, j614c, j616c, k114s, j704, j714s, j714c, j716s, j716c, k114c, k116s, k116c) | `vrr` | 0/4 | 0/4 | 2/7 | 0/5 | 0/9 |  |  |
| HDR (internal XDR panel) (only j316s, j314s, j314c, j316c, j414s, j414c, j416s, j416c, j504, j514s, j516s, j514c, j516c, j514m, j516m, j616s, j604, j614s, j614c, j616c, k114s, j704, j714s, j714c, j716s, j716c, k114c, k116s, k116c) | `hdr` | 0/4 | 0/4 | 1/7 | 0/5 | 0/9 |  |  |
| External display (USB-C/TB/HDMI) | `ext-display` | 0/11 | 1/12 | 0/12 | 2/12 | 1/14 | 0/3 | 0/1 |
| GPU full clocks + GL/Vulkan | `gpu` | 0/11 | 1/12 | 3/12 | 4/12 | 0/14 | 0/3 | 1/1 |
| Speakers (speakerguardd v2) | `speakers` | 0/11 | 0/12 | 3/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| Headphone jack | `headphones` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| Microphones (HQ default, LP hidden) | `mics` | 0/11 | 0/12 | 3/12 | 2/12 | 0/14 | 0/3 | 1/1 |
| Camera | `camera` | 0/11 | 0/12 | 4/12 | 2/12 | 1/14 | 0/3 | 1/1 |
| Wi-Fi | `wifi` | 0/11 | 0/12 | 4/12 | 3/12 | 1/14 | 0/3 | 1/1 |
| Bluetooth | `bluetooth` | 0/11 | 0/12 | 3/12 | 3/12 | 1/14 | 0/3 | 1/1 |
| Keyboard, trackpad, Force Touch | `input` | 0/11 | 0/12 | 1/12 | 3/12 | 1/14 | 0/3 | 1/1 |
| Touch ID / SEP | `touchid` | 0/11 | 0/12 | 2/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | `smc` | 0/11 | 1/12 | 1/12 | 2/12 | 1/14 | 0/3 | 1/1 |
| SMC battery + charging (incl. charge limit) | `battery` | 0/11 | 0/12 | 3/12 | 2/12 | 1/14 | 0/3 | 1/1 |
| Power profiles (low power / balanced / performance, macOS-like budgets) | `power-profiles` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| CPU frequency scaling (all clusters reach max, idle down) | `cpufreq` | 0/11 | 2/12 | 4/12 | 2/12 | 1/14 | 0/3 | 0/1 |
| Sleep (s2idle) + wake | `s2idle` | 0/11 | 1/12 | 4/12 | 4/12 | 0/14 | 0/3 | 1/1 |
| Deep sleep (SoC off) + wake | `deep-sleep` | 0/11 | 0/12 | 3/12 | 2/12 | 0/14 | 0/3 | 0/1 |
| Neural Engine | `ane` | 0/11 | 0/12 | 2/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | `video` | 0/11 | 1/12 | 3/12 | 1/12 | 1/14 | 0/3 | 1/1 |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | `video-enc` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| JPEG encode + decode (hardware) | `jpeg` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| ProRes encode + decode (hardware) | `prores` | 0/11 | 0/12 | 1/12 | 1/12 | 1/14 | 0/3 | 1/1 |
| Hardware scaler / colour converter (M2M) | `scaler` | 0/11 | 0/12 | 1/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| USB-C data, USB4/Thunderbolt | `usb` | 0/11 | 1/12 | 2/12 | 1/12 | 1/14 | 0/3 | 1/1 |
| HDMI-CEC (/dev/cec0) | `hdmi-cec` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| SDXC card reader (PCIe GL9755) | `sdcard` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| Wired Ethernet (1GbE / 10GbE) | `ethernet` | 0/11 | 1/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | `sensors-aop` | 0/11 | 0/12 | 2/12 | 2/12 | 0/14 | 0/3 | 0/1 |
| Keyboard backlight | `kbd-backlight` | 0/11 | 0/12 | 2/12 | 1/12 | 0/14 | 0/3 | 0/1 |
| Camera privacy indicator LED | `cam-privacy-led` | 0/11 | 0/12 | 2/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| Hardware AES crypto engine (apple-aes) | `crypto-aes` | 0/11 | 1/12 | 1/12 | 1/12 | 0/14 | 0/3 | 1/1 |
| NFC (Stockholm SPMI) | `nfc` | 0/11 | 0/12 | 0/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| OLED touchscreen (Kiwi) (only k114s, k114c, k116s, k116c) | `touchscreen` |  |  |  |  | 1/4 |  |  |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | `cpu-info` | 0/11 | 2/12 | 4/12 | 2/12 | 1/14 | 0/3 | 1/1 |
| Geekbench 6 CPU (single / multi) | `bench-cpu` | 0/11 | 0/12 | 4/12 | 0/12 | 0/14 | 0/3 | 0/1 |
| Geekbench 6 GPU (Vulkan + OpenCL) | `bench-gpu` | 0/11 | 0/12 | 1/12 | 1/12 | 0/14 | 0/3 | 0/1 |
