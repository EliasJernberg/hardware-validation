# MacBook Air

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | MacBook Air M1<br>`j313` T8103 | MacBook Air 13" M2<br>`j413` T8112 | MacBook Air 15" M2<br>`j415` T8112 | MacBook Air 13" M3<br>`j613` T8122 | MacBook Air 15" M3<br>`j615` T8122 | MacBook Air 13" M4<br>`j713` T8132 | MacBook Air 15" M4<br>`j715` T8132 | MacBook Air 13" M5<br>`j813` T8142 | MacBook Air 15" M5<br>`j815` T8142 |
|---|---|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j413/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| On the 27.2 stub (stub + system firmware upgraded) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | ⬜ | ⬜ | ⬜ |
| Internal display + brightness | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j413/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/linux/pull/3289#issuecomment-7385278606) | ⬜ | ⬜ | ⬜ |
| Notch / Dynamic Island: desktop kept below the camera housing, full panel usable | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4301) | ⬜ | ⬜ | ⬜ | ⬜ |
| External displays at Apple's maximum count for the chip (2 / 3 / 4 / 5 / 8 at once) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU Neural Accelerators (per-core matrix units, compute) | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7371470399) | ⬜ | ⬜ | ⬜ | ⬜ |
| Headphone jack | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7379843390) | [⚠️](https://github.com/aurora-silicon/asahi-audio/issues/53) | ⬜ | ⬜ | ⬜ | ⬜ |
| High-impedance headphones (auto 1.25 / 3 V RMS output) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Microphones (HQ default, LP hidden) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/speakerguardd/pull/332#issuecomment-7369948475) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| Mic hardware disconnect on lid close (capture recovers on open) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Camera | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4203) | [✅](https://github.com/aurora-silicon/linux/pull/4203#issuecomment-7383439562) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| 12MP Center Stage camera: full-resolution modes, auto-framing crop, Desk View | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| Wi-Fi 6 GHz band (Wi-Fi 6E / 7) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi 7 (320 MHz, MLO) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Bluetooth | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-bluetooth.log) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| Thread radio (802.15.4) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| Touch ID (built-in, or Magic Keyboard with Touch ID on desktops) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-touchid-forcetouch.log) | ⬜ | ⬜ | ⬜ | ⬜ |
| Secure Enclave: mailbox, secure storage, TRNG | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j413/20261204-checks.log) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| SMC battery + charging (incl. charge limit) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| MagSafe 3 charging + charge LED (amber/green) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| USB-C power delivery: charge from any USB-C port, fast charge, power to devices | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [⚠️](https://github.com/aurora-silicon/linux/issues/4306) | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j413/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| CPU idle states (deep idle, residency) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU performance counters (perf on every core type) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Arm SME matrix unit (M4 and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| Memory tagging (EMTE / Memory Integrity Enforcement, M5 and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Sleep (s2idle) + wake | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/pull/3786#issuecomment-7393104818) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7379843390) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377621066) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ |
| Reboot, power off, watchdog | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Neural Engine | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4052) | [✅](https://github.com/aurora-silicon/linux/pull/3887#issuecomment-7367371615) | ⬜ | ⬜ | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365908438) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7368022622) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| AV1 hardware decode (M3 / A18 Pro and later) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4101) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | ➖ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4183) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4102) | ⬜ | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [⚠️](https://github.com/aurora-silicon/linux/issues/4079) | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt / USB4 PCIe tunnelling (docks, NVMe enclosures) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| Keyboard backlight | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| Camera privacy indicator LED | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4201) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-camera-led.log) | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4182) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4106) | ⬜ | ⬜ | ⬜ |
| NFC (Stockholm SPMI) | ⬜ | ⬜ | ⬜ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j413/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366657144) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366752294) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | ⬜ | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19550737) | [✅](https://browser.geekbench.com/v6/cpu/19550758) | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | ⬜ | ⬜ | [✅](https://browser.geekbench.com/v6/compute/7000665) | [⚠️](https://github.com/aurora-silicon/mesa/issues/1571) | ⬜ | ⬜ | ⬜ | ⬜ |

71 of 459 applicable cells working (3 not applicable).

## Not working / partial

- ⚠️ **j413** Deep sleep (SoC off) + wake: #3786 + #4207 on main d6e13dec, own DTBs via aura-try, 27.2: deep 3/3 + s2idle PASS with TB eGPU drivers off; bound eGPU -> deep refused (PCIe-C -95), no s2idle fallback; not default on main until #3786 lands (https://github.com/aurora-silicon/linux/pull/3786#issuecomment-7393104818)
- ⚠️ **j613** Headphone jack: CS42L84 rev 36 + MacBook Air J613 Headphone Jack (/dev/input/event5) probe cleanly, SW_HEADPHONE_INSERT=False (nothing plugged); physical headset not yet tested (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7379843390)
- ⚠️ **j613** SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake: macsmc_hwmon 22 temps + 3 powers (fanless), macsmc_ac/battery, power/lid input event4, apple-pmu-rtc (/dev/rtc1) 5/5 deep-sleep wakes; physical lid/power-button press needs hands (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276)
- ⚠️ **j613** Power profiles (low power / balanced / performance, macOS-like budgets): power-profiles-daemon switches balanced <-> power-saver (P-cluster 4056 -> 2424 MHz and back); only balanced + power-saver offered, no performance profile (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276)
- ⚠️ **j613** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: apple-ave (/dev/video15): 1080p30 H.264 Y 41.28 dB, HEVC 8-bit Y 43.42 dB, HEVC 10-bit P010 ffmpeg decode PASS, venc_* off-0, 0 faults; no MCTF pre-filter on T8122 (#4105) (https://github.com/aurora-silicon/linux/issues/4105)
- ⚠️ **j613** JPEG encode + decode (hardware): both engines (/dev/video10 + /dev/video11) encode 720p NV12+NV16 Y 42.93 dB, jpg off-0, 0 faults; no hardware decode path (#4101) (https://github.com/aurora-silicon/linux/issues/4101)
- ⚠️ **j613** USB-C data, USB4/Thunderbolt: Type-C PD 2.0 (port0-2), phy-apple-atc, thunderbolt-apple-acio bound; physical USB4/TB peripheral row on 27.2 pending (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525)
- ⚠️ **j615** External display (USB-C/TB/HDMI): USB-C DP alt mode video 1920x1080, unplug/replug OK; no DP audio (linux#4301) (https://github.com/aurora-silicon/linux/issues/4301)
- ⚠️ **j615** Headphone jack: live 12-03 with Ryan: detection + auto-switch to headphones and back, L/R sound heard, buttons vol+/vol-/play-pause OK, headset mic records voice (-7 dBFS peak). Gap: default INPUT doesn't switch to the headset mic (asahi-audio#53) (https://github.com/aurora-silicon/asahi-audio/issues/53)
- ⚠️ **j615** Keyboard, trackpad, Force Touch: keyboard, trackpad, Force Click event OK (Ryan); Force Click does nothing in GNOME (no Quick Look preview): lane FORCE-CLICK (https://github.com/aurora-silicon/linux/issues/4021)
- ⚠️ **j615** Power profiles (low power / balanced / performance, macOS-like budgets): power-saver CPU leg macOS-like (P ceiling 2424 MHz; 8T P 1092/E 2748; SoC 16.5->7.5 W, 1T -35 % work); no GPU leg (GPU stays S8, #4306); performance = balanced caps (no HPM on Airs, as macOS) (https://github.com/aurora-silicon/linux/issues/4306)
- ⚠️ **j615** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: HEVC Main 1080p 37.25 dB / Main10 35.10 dB / 2160p 34.28 dB, H.264 34.26 dB (VBR 4 Mbit/s defaults, parity with other Macs), all frames, byte-identical reruns; no MCTF node on T8122 27.2 (no layout, #4105) (https://github.com/aurora-silicon/linux/issues/4105)
- ⚠️ **j615** JPEG encode + decode (hardware): hardware JPEG encode works (640x360); both apple-jpeg nodes are encoders, no decode node (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log)
- ⚠️ **j615** USB-C data, USB4/Thunderbolt: USB4 tbnet 8.59/7.48 Gb/s to M1 Pro; dwc3 device mode never attaches with data_role device (#4079); USB-C host w/ a device needs hands (https://github.com/aurora-silicon/linux/issues/4079)
- ⚠️ **j615** Geekbench 6 GPU (Vulkan + OpenCL): Vulkan GB6 ok; OpenCL (rusticl 26.3.0-34) clBuildProgram 'nir_shader not fully linked' (https://github.com/aurora-silicon/mesa/issues/1571)
- ⚠️ **j713** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 55.3 dB; HEVC 43.2 dB but duplicate pts (2 extra frames on decode); MCTF not checked (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log)
- ⚠️ **j713** JPEG encode + decode (hardware): hardware encode 39.5 dB; no hardware decode node exposed (both apple-jpeg nodes encode) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log)
- ⚠️ **j713** Hardware scaler / colour converter (M2M): converts but ignores the CAPTURE size (640x360 -> 320x180 returns 640x360); scaling is linux#4165 (https://github.com/aurora-silicon/linux/issues/4102)
- ❌ **j713** Hardware AES crypto engine (apple-aes): apple-aes loads but no T8132 AES node on main; nothing registered (https://github.com/aurora-silicon/linux/pull/4106)

