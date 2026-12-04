# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see CONTRIBUTING.md). Every change is a commit, so `git log -p status/<board>.yml` shows the history.

## M3

| Feature | MacBook Air 13" M3<br>`j613` T8122 | MacBook Air 15" M3<br>`j615` T8122 | MacBook Pro 14" M3<br>`j504` T8122 | iMac 24" M3 (2 ports)<br>`j433` T8122 | iMac 24" M3 (4 ports)<br>`j434` T8122 | MacBook Pro 14" M3 Pro<br>`j514s` T6030 | MacBook Pro 16" M3 Pro<br>`j516s` T6030 | MacBook Pro 14" M3 Max (16-core)<br>`j514c` T6031 | MacBook Pro 16" M3 Max (16-core)<br>`j516c` T6031 | MacBook Pro 14" M3 Max (14-core)<br>`j514m` T6034 | MacBook Pro 16" M3 Max (14-core)<br>`j516m` T6034 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline, 27.2 stub) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Internal display + brightness | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/pull/4058) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/pull/4059) | ⬜ | ⬜ |
| Variable refresh rate (VRR / adaptive sync) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4058#issuecomment-7371559147) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| HDR (internal XDR panel) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4171) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4301) | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/aura/pull/636) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4051) | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7371470399) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| Headphone jack | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7379843390) | [⚠️](https://github.com/aurora-silicon/asahi-audio/issues/53) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| Microphones (HQ default, LP hidden) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/speakerguardd/pull/332#issuecomment-7369948475) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Camera | [✅](https://github.com/aurora-silicon/linux/pull/4203) | [✅](https://github.com/aurora-silicon/linux/pull/4203#issuecomment-7383439562) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Wi-Fi | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Bluetooth | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-bluetooth.log) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| Touch ID / SEP | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-touchid-forcetouch.log) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/pull/3818) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406) | ⬜ | ⬜ |
| SMC battery + charging (incl. charge limit) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ➖ | ➖ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [⚠️](https://github.com/aurora-silicon/linux/issues/4306) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406) | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7371510574) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372157332) | ⬜ | ⬜ |
| Sleep (s2idle) + wake | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366416766) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4159) | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7379843390) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377621066) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| Neural Engine | [✅](https://github.com/aurora-silicon/linux/pull/4052) | [✅](https://github.com/aurora-silicon/linux/pull/3887#issuecomment-7367371615) | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4022) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4022) | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365908438) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7368022622) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021) | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4089) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4089) | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | [⚠️](https://github.com/aurora-silicon/linux/issues/4101) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4101) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4101) | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4093) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4093) | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | [✅](https://github.com/aurora-silicon/linux/pull/4183) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/2804) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/2804) | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7365858525) | [⚠️](https://github.com/aurora-silicon/linux/issues/4079) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401877789) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372157332) | ⬜ | ⬜ |
| HDMI-CEC (/dev/cec0) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4117) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4117) | ⬜ | ⬜ |
| SDXC card reader (PCIe GL9755) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406) | ⬜ | ⬜ |
| Wired Ethernet (1GbE / 10GbE) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ➖ | ⬜ | ➖ | ⬜ | ⬜ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4109) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4109) | ⬜ | ⬜ |
| Keyboard backlight | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7377347276) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406) | ⬜ | ⬜ |
| Camera privacy indicator LED | [✅](https://github.com/aurora-silicon/linux/pull/4201) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j615/20261204-camera-led.log) | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4111) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4111) | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | [✅](https://github.com/aurora-silicon/linux/pull/4182) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4103) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4103) | ⬜ | ⬜ |
| NFC (Stockholm SPMI) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4112) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4112) | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366657144) | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7366752294) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944) | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7370326948) | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | [✅](https://browser.geekbench.com/v6/cpu/19550737) | [✅](https://browser.geekbench.com/v6/cpu/19550758) | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19551704) | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19551275) | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | [✅](https://browser.geekbench.com/v6/compute/7000665) | [⚠️](https://github.com/aurora-silicon/mesa/issues/1571) | ⬜ | ⬜ | ⬜ | ⬜ | [⚠️](https://browser.geekbench.com/v6/compute/7001188) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4051) | ⬜ | ⬜ |

74 of 411 applicable cells working (18 not applicable).

### Not working / partial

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
- ⚠️ **j516s** Panel refresh rates (ProMotion 120/60/... switching, no DCP crash): 120 Hz only with #4058 (draft); main lists 60/59.94/50/48/47.95 whose mode set is untested on T6030 and crashes the DCP on T6031; paced rates are #4059 (https://github.com/aurora-silicon/linux/pull/4058)
- ⚠️ **j516s** HDR (internal XDR panel): row by the M3 lead: EDR switches cleanly, but PQ 100/203/1600 nits all draw 27 W (https://github.com/aurora-silicon/linux/issues/4171)
- ❌ **j516s** External display (USB-C/TB/HDMI): eDP-1 is the only connector: both external DCPs left disabled, the loader did not hand them over; no monitor attached (https://github.com/aurora-silicon/aura/pull/636)
- ⚠️ **j516s** Headphone jack: CS42L84 and jack detection state read (off, nothing plugged); no headset tested (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ⚠️ **j516s** Microphones (HQ default, LP hidden): HPAI 48 kHz 3-ch live, -78 dBFS RMS in a quiet room, default effect_output.j516-mic, LPAI hidden; no tone or voice check (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ⚠️ **j516s** Keyboard, trackpad, Force Touch: keyboard, 16-slot trackpad, Force Click, lid switch bound; no key or touch events exercised (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ⚠️ **j516s** Touch ID / SEP: SEP Touch ID works across sleep; deep sleep fix pending in #3818 (https://github.com/aurora-silicon/linux/pull/3818)
- ⚠️ **j516s** SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake: 22 sensors, AC, fan tach (0 rpm, stayed off to 74.7 C), RTC read; fan spin, lid and power button events need hands (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ⚠️ **j516s** SMC battery + charging (incl. charge limit): full, AC online, charge limit 80/75 written, read back and restored; charging below 100 % not observed (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ⚠️ **j516s** Power profiles (low power / balanced / performance, macOS-like budgets): power-saver caps 12 threads 46.2 -> 14.3 W and back; only balanced + power-saver offered, no performance profile (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ❌ **j516s** Neural Engine: no ANE node on main's T6030 DT, no /dev/accel (https://github.com/aurora-silicon/linux/pull/4022)
- ❌ **j516s** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: video-encoder@2cd100000 is disabled in the DT, no encoder device (https://github.com/aurora-silicon/linux/issues/4089)
- ⚠️ **j516s** JPEG encode + decode (hardware): encode on both engines NV12+NV16 16/16 frames, Y 42.8-43.6 dB at q75; no hardware decode path (#4101) (https://github.com/aurora-silicon/linux/issues/4101)
- ❌ **j516s** ProRes encode + decode (hardware): no ProRes node or T6030 match, no device (https://github.com/aurora-silicon/linux/issues/4093)
- ❌ **j516s** Hardware scaler / colour converter (M2M): scaler@391000000 unbound: apple,t6030-scaler missing in the driver (#2804 adds it) (https://github.com/aurora-silicon/linux/pull/2804)
- ❌ **j516s** HDMI-CEC (/dev/cec0): no /dev/cec0 (external display path is off) (https://github.com/aurora-silicon/linux/issues/4117)
- ⚠️ **j516s** SDXC card reader (PCIe GL9755): GL9755 bound, mmc0 up; no card inserted (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ⚠️ **j516s** AOP sensors (ambient light / TrueTone, lid angle, accel/gyro): ALS, ALS temperature, lid angle, devmotion6 present; accelerometer and gyro nodes missing (#4109) (https://github.com/aurora-silicon/linux/issues/4109)
- ⚠️ **j516s** Keyboard backlight: 0/64/255/128 written and read back, aurora-kbd-light active; light not looked at (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944)
- ❌ **j516s** Camera privacy indicator LED: no camera indicator LED device (https://github.com/aurora-silicon/linux/issues/4111)
- ❌ **j516s** Hardware AES crypto engine (apple-aes): crypto@28900c000 unbound: apple,t6030-aes missing in apple-aes (https://github.com/aurora-silicon/linux/issues/4103)
- ❌ **j516s** NFC (Stockholm SPMI): no NFC device or driver bound (https://github.com/aurora-silicon/linux/issues/4112)
- ⚠️ **j516s** Geekbench 6 GPU (Vulkan + OpenCL): GB 6.7.1 Vulkan done on Mesa f4a749126043; OpenCL not run; receipt https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7372881944 (https://browser.geekbench.com/v6/compute/7001188)
- ⚠️ **j516c** Panel refresh rates (ProMotion 120/60/... switching, no DCP crash): 27.2 stub: verified PASS on PR #4059 (3456x2234 @ 120/60/59.94/50/48/47.95 Hz seamless allow_modeset=0, 0 DCP errors); main locked to 120 Hz until #4059 merges (https://github.com/aurora-silicon/linux/pull/4059)
- ❌ **j516c** External display (USB-C/TB/HDMI): 27.2 stub: dcpext0 disabled on main; local aura+linux prototype booted cleanly on J516c (PMP ACK, DPTX0/1, crossbar, DP-1..3 registered), awaiting attached USB-C monitor HPD=1 for live EDID/modeset/page-flip before opening PRs (https://github.com/aurora-silicon/linux/issues/4021)
- ❌ **j516c** GPU full clocks + GL/Vulkan: 27.2 stub: #656+#4051 hand off & admit g15c 27.2 b000 (sha256 a158cd77..., 14 ADT perf states, pmgr-before==after, gfx off-0, +13 mW idle) and refuse start -524; no render node until G15C 27.2 runtime lands (https://github.com/aurora-silicon/linux/pull/4051)
- ⚠️ **j516c** Speakers (speakerguardd v2): 27.2 stub: macaudio (AppleJ516)+cs42l84+Speaker Sense bound; aurora-speaker-upgrade keeps kernel floor (AID29 unqualified); silent check only, no audible playback run (https://github.com/aurora-silicon/linux/issues/4021)
- ⚠️ **j516c** Headphone jack: 27.2 stub: cs42l84 rev 36 + MacBook Pro J516 Headphone Jack evdev + ALSA jack/DAC/ADC kctls bound (presence only; no headset plugged remotely) (https://github.com/aurora-silicon/linux/issues/4021)
- ⚠️ **j516c** Bluetooth: 27.2 stub: hci_bcm4377 (hci0) Powered: yes (presence only; no device paired or transfer tested) (https://github.com/aurora-silicon/linux/issues/4021)
- ⚠️ **j516c** Keyboard, trackpad, Force Touch: 27.2 stub: Apple MTP keyboard, multi-touch, Force Click & SMC power/lid bound, 0 MT start timeouts (presence only; no remote events injected) (https://github.com/aurora-silicon/linux/issues/4021)
- ❌ **j516c** Touch ID / SEP: 27.2 stub: apple_sep reports no platform profile for this SoC (SEP stays disabled); fprintd fails to activate (https://github.com/aurora-silicon/linux/issues/4021)
- ⚠️ **j516c** SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake: 27.2 stub: macsmc_hwmon 29 temps + 4 power rails + 2 fan tachs (0 RPM idle, spun up to 1353/1455 RPM in #4168 Boot 4 soak), macsmc_ac/battery, SMC power/lid input event3, macsmc-rtc + apple-pmu-rtc (#4159 2/2 wakes); physical lid/power button not exercised remotely (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406)
- ⚠️ **j516c** Power profiles (low power / balanced / performance, macOS-like budgets): 27.2 stub: power-profiles-daemon 0.30 switches balanced <-> power-saver (P-clusters 4056 -> 2424 MHz idle cap; 16-thread load 84.38 -> 25.15 W -> 85.06 W); only balanced + power-saver offered, no performance profile (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406)
- ❌ **j516c** Deep sleep (SoC off) + wake: 27.2 stub: aura publishes aurora,s2r-mailbox, but apple,t6031-sleep (dual-bank Max PMGR, 3 CPU clusters, 8 AMCCs/32 DCSs) requires a T6031 macOS HV sleep trace for unobservable commit/retention/MCC/APCIE/wake sequences (https://github.com/aurora-silicon/linux/issues/4021)
- ❌ **j516c** Neural Engine: 27.2 stub: no ANE device node in t6031 DT on main (no /dev/accel*); T603x ANE description/refusal tracked in #4022 (https://github.com/aurora-silicon/linux/pull/4022)
- ⚠️ **j516c** Video decode (AVD: H.264/HEVC/VP9/AV1): 27.2 stub: AVD /dev/video12 (libva-v4l2-request-avd) H.264/VP9/AV1 1080p30 3/3 bit-exact vs sw (IRQ-proven: 120/120/62) + JPEG enc bound; Gap: ave0/ave1 disabled in t6031-peripherals.dtsi (https://github.com/aurora-silicon/linux/issues/4021)
- ❌ **j516c** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: 27.2 stub: video-encoder@285100000 and @3c5100000 are status=disabled in t6031-peripherals.dtsi and apple-ave lacks apple,t6031-ave match; no encoder device (https://github.com/aurora-silicon/linux/issues/4089)
- ⚠️ **j516c** JPEG encode + decode (hardware): 27.2 stub: both apple-jpeg engines (/dev/video10 + /dev/video11, HWREV 0xf0008) encode 1280x720 q75 NV12+NV16 (Y 42.43 dB, 16/16 IRQs each, 0 errors); encode-only, no hardware decode path (#4101) (https://github.com/aurora-silicon/linux/issues/4101)
- ❌ **j516c** ProRes encode + decode (hardware): 27.2 stub: video-codec@2c5000000 and @287000000 (apple,t6031-prores) present in DT, but apple-prores lacks T6031 match; both unbound (#4093) (https://github.com/aurora-silicon/linux/issues/4093)
- ❌ **j516c** Hardware scaler / colour converter (M2M): 27.2 stub: scaler@407000000 and @3c7000000 (apple,t6031-scaler) present in DT, but apple-scaler lacks T6031 match on main; both unbound (#2804) (https://github.com/aurora-silicon/linux/pull/2804)
- ❌ **j516c** HDMI-CEC (/dev/cec0): 27.2 stub: cec module loaded by appledrm, no /dev/cec0 (external display / HDMI path disabled on main; #4117) (https://github.com/aurora-silicon/linux/issues/4117)
- ⚠️ **j516c** SDXC card reader (PCIe GL9755): 27.2 stub: PCI 02:00.0 Genesys Logic GL9755 (17a0:9755) bound to sdhci-pci (ADMA 64-bit), mmc0 host up; no SD card inserted (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406)
- ⚠️ **j516c** AOP sensors (ambient light / TrueTone, lid angle, accel/gyro): 27.2 stub: AOP IIO live for ALS (lux + colortemp), ALS temp, lid angle (las), and devmotion6; accelerometer and gyro nodes missing (#4109) (https://github.com/aurora-silicon/linux/issues/4109)
- ⚠️ **j516c** Keyboard backlight: 27.2 stub: white:kbd_backlight (max 255) write/readback 0/64/255/128/0 exact, aurora-kbd-light 0.1.0-6 active on ALS+lid; physical LED not visually verified remotely (https://github.com/aurora-silicon/linux/issues/4021#issuecomment-7401764406)
- ❌ **j516c** Camera privacy indicator LED: 27.2 stub: no camera privacy indicator LED device in /sys/class/leds/ or DT (#4111) (https://github.com/aurora-silicon/linux/issues/4111)
- ❌ **j516c** Hardware AES crypto engine (apple-aes): 27.2 stub: crypto@39100c000 (apple,t6031-aes) present in DT, but apple-aes lacks T6031 match on main; unbound (#4103) (https://github.com/aurora-silicon/linux/issues/4103)
- ❌ **j516c** NFC (Stockholm SPMI): 27.2 stub: no Stockholm NFC DT node, /dev/nfc* device, or driver bound (#4112) (https://github.com/aurora-silicon/linux/issues/4112)
- ❌ **j516c** Geekbench 6 GPU (Vulkan + OpenCL): 27.2 stub: no GPU render node yet (blocked on T6031 G15C 27.2 runtime after #4051) (https://github.com/aurora-silicon/linux/pull/4051)

## M4

| Feature | MacBook Pro 16" M4 Pro<br>`j616s` T6040 | MacBook Air 13" M4<br>`j713` T8132 | MacBook Pro 14" M4<br>`j604` T8132 | MacBook Air 15" M4<br>`j715` T8132 | Mac mini M4<br>`j773g` T8132 | iMac 24" M4 (2 ports)<br>`j623` T8132 | iMac 24" M4 (4 ports)<br>`j624` T8132 | MacBook Pro 14" M4 Pro<br>`j614s` T6040 | Mac mini M4 Pro<br>`j773s` T6040 | MacBook Pro 14" M4 Max<br>`j614c` T6041 | MacBook Pro 16" M4 Max<br>`j616c` T6041 | Mac Studio M4 Max<br>`j575c` T6041 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline, 27.2 stub) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Internal display + brightness | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/pull/3289#issuecomment-7385278606) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-refresh.log) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Variable refresh rate (VRR / adaptive sync) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-refresh.log) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDR (internal XDR panel) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | [✅](https://github.com/aurora-silicon/linux/pull/4020#issuecomment-7387201640) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3699#issuecomment-7369521316) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Headphone jack | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Microphones (HQ default, LP hidden) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Camera | [✅](https://github.com/aurora-silicon/linux/issues/4094) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Bluetooth | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Keyboard, trackpad, Force Touch | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Touch ID / SEP | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMC battery + charging (incl. charge limit) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Sleep (s2idle) + wake | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Deep sleep (SoC off) + wake | [⚠️](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917) | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374247896) | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4007) | ⬜ | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4158) | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |
| Neural Engine | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | [⚠️](https://github.com/aurora-silicon/linux/pull/3896) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | [⚠️](https://github.com/aurora-silicon/linux/issues/4101) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | [✅](https://github.com/aurora-silicon/linux/issues/4094) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | [⚠️](4094) | [⚠️](https://github.com/aurora-silicon/linux/issues/4102) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI-CEC (/dev/cec0) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SDXC card reader (PCIe GL9755) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wired Ethernet (1GbE / 10GbE) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Keyboard backlight | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Camera privacy indicator LED | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [❌](https://github.com/aurora-silicon/linux/pull/4106) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| NFC (Stockholm SPMI) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-checks.log) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7374330614) | ⬜ |

49 of 459 applicable cells working (9 not applicable).

### Not working / partial

- ⚠️ **j616s** Variable refresh rate (VRR / adaptive sync): +vrr modes (60/120) accepted and shown as current; adaptive frame pacing not measured (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j616s/20261204-refresh.log)
- ⚠️ **j616s** Deep sleep (SoC off) + wake: first deep cycle per boot works (0.41 s); then dwc3-apple 392280000.usb fails to restart (-110) and later sleeps abort at prepare; same on fleet94 (https://github.com/aurora-silicon/linux/issues/4155#issuecomment-7377084917)
- ⚠️ **j616s** Video decode (AVD: H.264/HEVC/VP9/AV1): 17/19 clips bit-exact (H.264, HEVC 8/10/HDR10 to 8K, VP9 p0/p2, AV1 8/10-bit multi-tile to 4K); AV1 8K x2 fail (FIFO overflow, #3896 merged, not in this kernel) (https://github.com/aurora-silicon/linux/pull/3896)
- ⚠️ **j616s** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264/HEVC/Main10 1080p+2160p 6/6 decode clean; no MCTF node (T6040 layout unqualified, #4105) (https://github.com/aurora-silicon/linux/issues/4105)
- ⚠️ **j616s** JPEG encode + decode (hardware): default kernel: encode on both engines (16/16, Y 36.8 dB q75), no decode node. Fix https://github.com/aurora-silicon/linux/pull/4160 verified on this Mac: HW decode max diff 1 vs ffmpeg on 20 files, gst v4l2jpegdec (https://github.com/aurora-silicon/linux/issues/4101)
- ⚠️ **j616s** Hardware scaler / colour converter (M2M): scales (11/11 at requested size, PSNR as PR) with unmerged linux#4165; main still converts only (4094)
- ⚠️ **j713** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 55.3 dB; HEVC 43.2 dB but duplicate pts (2 extra frames on decode); MCTF not checked (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log)
- ⚠️ **j713** JPEG encode + decode (hardware): hardware encode 39.5 dB; no hardware decode node exposed (both apple-jpeg nodes encode) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j713/20261204-checks.log)
- ⚠️ **j713** Hardware scaler / colour converter (M2M): converts but ignores the CAPTURE size (640x360 -> 320x180 returns 640x360); scaling is linux#4165 (https://github.com/aurora-silicon/linux/issues/4102)
- ❌ **j713** Hardware AES crypto engine (apple-aes): apple-aes loads but no T8132 AES node on main; nothing registered (https://github.com/aurora-silicon/linux/pull/4106)
- ❌ **j773g** Deep sleep (SoC off) + wake: refused on main: no ANS PCIe windows (#4007), no display-power on dcpext0/1 (https://github.com/aurora-silicon/linux/pull/4007)
- ❌ **j614s** Deep sleep (SoC off) + wake: node disabled; 26.6.2 test of the bare node reset the Mac, #4158 carries the rest of the J616s wiring (https://github.com/aurora-silicon/linux/pull/4158)

## M5

| Feature | MacBook Pro 14" M5 Pro (OLED)<br>`k114s` T6050 |
|---|---|
| Boot to desktop (default cmdline, 27.2 stub) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Internal display + brightness | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) | ⬜ |
| Variable refresh rate (VRR / adaptive sync) | ⬜ |
| HDR (internal XDR panel) | ⬜ |
| External display (USB-C/TB/HDMI) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| GPU full clocks + GL/Vulkan | ⬜ |
| Speakers (speakerguardd v2) | ⬜ |
| Headphone jack | ⬜ |
| Microphones (HQ default, LP hidden) | ⬜ |
| Camera | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Wi-Fi | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Bluetooth | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Keyboard, trackpad, Force Touch | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Touch ID / SEP | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| SMC battery + charging (incl. charge limit) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Sleep (s2idle) + wake | ⬜ |
| Deep sleep (SoC off) + wake | ⬜ |
| Neural Engine | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| JPEG encode + decode (hardware) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| ProRes encode + decode (hardware) | [✅](https://github.com/aurora-silicon/linux/issues/4094) |
| Hardware scaler / colour converter (M2M) | [❌](https://github.com/aurora-silicon/linux/issues/4104) |
| USB-C data, USB4/Thunderbolt | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| HDMI-CEC (/dev/cec0) | ⬜ |
| SDXC card reader (PCIe GL9755) | ⬜ |
| Wired Ethernet (1GbE / 10GbE) | ➖ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Keyboard backlight | ⬜ |
| Camera privacy indicator LED | ⬜ |
| Hardware AES crypto engine (apple-aes) | [❌](https://github.com/aurora-silicon/linux/pull/4107) |
| NFC (Stockholm SPMI) | ➖ |
| OLED touchscreen (Kiwi) | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log) |
| Geekbench 6 CPU (single / multi) | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ |

14 of 38 applicable cells working (2 not applicable).

### Not working / partial

- ⚠️ **k114s** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 encode 55.3 dB; HEVC encode not scored here; MCTF not checked (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log)
- ⚠️ **k114s** JPEG encode + decode (hardware): hardware JPEG encode works (640x360); both apple-jpeg nodes are encoders, no decode node (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log)
- ❌ **k114s** Hardware scaler / colour converter (M2M): default DT: both T6050 scalers disabled. Fix https://github.com/aurora-silicon/linux/pull/4156 verified on this Mac (aura-try trial): both bound at boot, 1218 jobs 0 errors (https://github.com/aurora-silicon/linux/issues/4104)
- ⚠️ **k114s** AOP sensors (ambient light / TrueTone, lid angle, accel/gyro): ALS lux and ALS temp live; device-motion quaternion empty, no accel/gyro/lid-angle devices (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log)
- ❌ **k114s** Hardware AES crypto engine (apple-aes): no T6050 AES engine registered on this kernel (https://github.com/aurora-silicon/linux/pull/4107)
- ⚠️ **k114s** OLED touchscreen (Kiwi): Apple MTP touch screen enumerates (INPUT_PROP_DIRECT); touches not exercised (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/k114s/20261204-checks.log)

## A18 Pro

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

### Not working / partial

- ⚠️ **j700** CPU frequency scaling (all clusters reach max, idle down): 1-core load: E reaches 2424/2424 MHz; P reaches 3756 of 4044 MHz (93%); both drop at idle (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 encode 55.6 dB; HEVC encode not scored here; MCTF node present, not checked (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** JPEG encode + decode (hardware): hardware JPEG encode works (640x360); both apple-jpeg nodes are encoders, no decode node (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)
- ⚠️ **j700** Hardware scaler / colour converter (M2M): converts but ignores the CAPTURE size; scaling is linux#4165 (https://github.com/aurora-silicon/linux/issues/4102)
- ⚠️ **j700** AOP sensors (ambient light / TrueTone, lid angle, accel/gyro): ALS lux live; no accel/gyro/lid-angle devices exposed (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j700/20261204-checks.log)

## M1

| Feature | MacBook Pro 16" M1 Pro<br>`j316s` T6000 |
|---|---|
| Boot to desktop (default cmdline, 27.2 stub) | ⬜ |
| Internal display + brightness | ⬜ |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) | ⬜ |
| Variable refresh rate (VRR / adaptive sync) | ⬜ |
| HDR (internal XDR panel) | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ |
| Speakers (speakerguardd v2) | ⬜ |
| Headphone jack | ⬜ |
| Microphones (HQ default, LP hidden) | ⬜ |
| Camera | ⬜ |
| Wi-Fi | ⬜ |
| Bluetooth | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ |
| Touch ID / SEP | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ |
| SMC battery + charging (incl. charge limit) | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ |
| Sleep (s2idle) + wake | ⬜ |
| Deep sleep (SoC off) + wake | [❌](https://github.com/aurora-silicon/linux/issues/2198) |
| Neural Engine | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ |
| JPEG encode + decode (hardware) | ⬜ |
| ProRes encode + decode (hardware) | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ |
| HDMI-CEC (/dev/cec0) | ⬜ |
| SDXC card reader (PCIe GL9755) | ⬜ |
| Wired Ethernet (1GbE / 10GbE) | ⬜ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | ⬜ |
| Keyboard backlight | ⬜ |
| Camera privacy indicator LED | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ |
| NFC (Stockholm SPMI) | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ |

0 of 39 applicable cells working (0 not applicable).

### Not working / partial

- ❌ **j316s** Deep sleep (SoC off) + wake: #3534 305ef36c + J316s &sleep node, own DTB via aura-try, OS 13.5 / system fw 26.2: reset ~30 s after entry 2/2 (https://github.com/aurora-silicon/linux/issues/2198)

## M2

| Feature | MacBook Air 13" M2<br>`j413` T8112 | Mac mini M2<br>`j473` T8112 |
|---|---|---|
| Boot to desktop (default cmdline, 27.2 stub) | ⬜ | ⬜ |
| Internal display + brightness | ⬜ | ⬜ |
| Panel refresh rates (ProMotion 120/60/... switching, no DCP crash) | ⬜ | ⬜ |
| Variable refresh rate (VRR / adaptive sync) | ⬜ | ⬜ |
| HDR (internal XDR panel) | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | ⬜ |
| Headphone jack | ⬜ | ⬜ |
| Microphones (HQ default, LP hidden) | ⬜ | ⬜ |
| Camera | ⬜ | ⬜ |
| Wi-Fi | ⬜ | ⬜ |
| Bluetooth | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ | ⬜ |
| Touch ID / SEP | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ | ⬜ |
| SMC battery + charging (incl. charge limit) | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ | ⬜ |
| Sleep (s2idle) + wake | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | [⚠️](https://github.com/aurora-silicon/linux/pull/3786#issuecomment-7393104818) | [❌](https://github.com/aurora-silicon/linux/issues/4226) |
| Neural Engine | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9/AV1) | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ | ⬜ |
| HDMI-CEC (/dev/cec0) | ⬜ | ⬜ |
| SDXC card reader (PCIe GL9755) | ⬜ | ⬜ |
| Wired Ethernet (1GbE / 10GbE) | ⬜ | ⬜ |
| AOP sensors (ambient light / TrueTone, lid angle, accel/gyro) | ⬜ | ⬜ |
| Keyboard backlight | ⬜ | ⬜ |
| Camera privacy indicator LED | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ | ⬜ |
| NFC (Stockholm SPMI) | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | ⬜ |

0 of 78 applicable cells working (0 not applicable).

### Not working / partial

- ⚠️ **j413** Deep sleep (SoC off) + wake: #3786 + #4207 on main d6e13dec, own DTBs via aura-try, 27.2: deep 3/3 + s2idle PASS with TB eGPU drivers off; bound eGPU -> deep refused (PCIe-C -95), no s2idle fallback; not default on main until #3786 lands (https://github.com/aurora-silicon/linux/pull/3786#issuecomment-7393104818)
- ❌ **j473** Deep sleep (SoC off) + wake: main d6e13dec + #3786 + #4207, own DTB via aura-try, 27.2: commit hangs -> 60 s watchdog reset 4/4; s2idle works (https://github.com/aurora-silicon/linux/issues/4226)
