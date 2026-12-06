# Mac mini

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | Mac mini M1<br>`j274` T8103 | Mac mini M2<br>`j473` T8112 | Mac mini M2 Pro<br>`j474s` T6020 | Mac mini M4<br>`j773g` T8132 | Mac mini M4 Pro<br>`j773s` T6040 | Mac mini M5 Pro<br>`j873s` T6050 | Mac mini M6<br>`j873g` T8152 |
|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-edge-c12062302-5b572f4c.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| On the 27.2 stub (stub + system firmware upgraded) | [✅](https://github.com/aurora-silicon/aurora-installer/pull/333) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4507#issuecomment-7441559997) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Multiple external displays at Apple's maximum count (2 / 3 / 4 / 5 / 8 at once) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI port: native output (mode set, hot-plug) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI 8K 60 Hz / 4K 240 Hz / VRR (48 Gbps HDMI 2.1) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ | ⬜ | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-pass3-sweep.log) | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-edge-c12062302-5b572f4c.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ➖ | ➖ | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-pass3-sweep.log) | ⬜ | ⬜ | ⬜ |
| GPU Neural Accelerators (per-core matrix units, compute) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-speakers-sgv2.log) | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4155) | ⬜ | ⬜ | ⬜ |
| Headphone jack | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4678) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| High-impedance headphones (auto 1.25 / 3 V RMS output) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/f0582530f62170490974d510930638ae223d6040/evidence/j473/20261205-stock-wifi-usb.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Wi-Fi 6 GHz band (Wi-Fi 6E / 7) | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-wifi-6ghz-join.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi 7 (320 MHz, MLO) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Bluetooth | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/3087886020f30a1ce9043186666c9c591dffdb4f/evidence/j473/20261205-stock-bluetooth-hogp.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Thread radio (802.15.4) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ | ➖ | ⬜ | ➖ | ⬜ | ⬜ | ⬜ |
| Touch ID on an external Magic Keyboard with Touch ID | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Secure Enclave: mailbox, secure storage, TRNG | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4547#issuecomment-7441613564) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| USB-C power delivery: charge from any USB-C port, fast charge, power to devices | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4383) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/a11d79272fe30a047da1be8f3596e43377798915/evidence/j473/20261205-m2-cpu-perf-boost-160920.txt) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| CPU idle states (deep idle, residency) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| CPU performance counters (perf on every core type) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Arm SME matrix unit (M4 and later) | ➖ | ➖ | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Memory tagging (EMTE / Memory Integrity Enforcement, M5 and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Sleep (s2idle) + wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-edge-c12062302-5b572f4c.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4226) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Reboot, power off, watchdog | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-boot-nvram.log) | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Neural Engine | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-ane-hdmi-audio.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4523#issuecomment-7441485183) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-pass3-sweep.log) | ⬜ | ⬜ | ⬜ |
| AV1 hardware decode (M3 / A18 Pro and later) | ➖ | ➖ | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-media-parity.log) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | ⬜ | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-jpeg-decode-stock.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-prores.log) | ⬜ | [❌](https://github.com/aurora-silicon/aurora-installer/issues/349) | ⬜ | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/f0582530f62170490974d510930638ae223d6040/evidence/j473/20261205-stock-wifi-usb.log) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/pull/2683) | ⬜ | ⬜ | ⬜ |
| Thunderbolt / USB4 PCIe tunnelling (docks, NVMe enclosures) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261207-usb4-pcie-egpu-ro.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External GPU acceleration over Thunderbolt / USB4 (every Mac with Thunderbolt) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4736) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt/USB4 tunnelled displays (DP over TB docks / eGPU passthrough) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt 5 (80 Gb/s, 120 Gb/s Bandwidth Boost) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ➖ |
| USB-A ports | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ➖ | ➖ | ➖ | ➖ |
| HDMI-CEC (/dev/cec0) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wired Ethernet (1 / 2.5 / 10 GbE) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Wake on LAN / WLAN (magic packet over Ethernet, or Wi-Fi on Macs without Ethernet) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync-rows.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| NFC (Stockholm, Apple Pay controller on SPMI) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-nfc-stockholm-identity.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-m2-cpu-perf-memory-163655.txt) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19558809) | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19564319) | ⬜ | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | [✅](https://browser.geekbench.com/v6/compute/7006139) | ⬜ | [✅](https://browser.geekbench.com/v6/compute/7006193) | ⬜ | ⬜ | ⬜ |

68 of 339 applicable cells working (3 not applicable).

## Not working / partial

- ⚠️ **j473** Headphone jack: plays and detects, but mono, no auto-switch, inline buttons dead (#4678) (https://github.com/aurora-silicon/linux/issues/4678)
- ⚠️ **j473** Power profiles (low power / balanced / performance, macOS-like budgets): Stub 27.2. CPU leg works (Power Saver lowers E/P ceilings to 2004000/1968000 kHz). GPU leg: linux#4762 (merged 4eef05b9) makes G14 fw 27.2 obey the CLPC GPU cap (dev row: 12 W target -> ceiling S8->S1, GPU ~3-4 W -> 1.1 W, restored on Balanced), but on the mini SMC PHPC reads 0 mW and the ADT Low Power target is 30 W, so the cap never engages (source-equivalent kernel 1013e5ae: level 0, no regression, soak 0 fail). Needs a power-policy decision (routed to ORCH5). (https://github.com/aurora-silicon/linux/issues/4383)
- ❌ **j473** Deep sleep (SoC off) + wake: Stub 27.2. Prior diagnostic one-shot at 866a4a28 (1675a623 plus PMU trace notes, deep enabled in its own DTB) reaches the end of the commit, never wakes, and resets on WD2. Saved nightly continues to use s2idle. (https://github.com/aurora-silicon/linux/issues/4226)
- ⚠️ **j473** External GPU acceleration over Thunderbolt / USB4 (every Mac with Thunderbolt): first eGPU on M2 mini: GTX 1080 hot-plug, nouveau bind, GL (NV134) + Vulkan (NVK) OK, HDMI scanout OK; GNOME desktop breaks (#4736) (https://github.com/aurora-silicon/linux/issues/4736)
- ❌ **j773g** Speakers (speakerguardd v2): Internal SN012776 speaker amp (i2c3 codec@38) is disabled in DT pending sound card and speakerguardd v2 protection profile (linux#4155) (https://github.com/aurora-silicon/linux/issues/4155)
- ⚠️ **j773g** Boot NVRAM: set startup disk, reboot to macOS / recovery: /dev/mtd2 nvram present, asahi-nvram read returns 37 variables; startup-disk write and reboot to macOS/recovery not exercised (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log)
- ⚠️ **j773g** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: direct V4L2 on /dev/video15 (apple-ave): H.264 10/10 frames 51.43 dB PSNR, HEVC 10/10 frames 56.23 dB PSNR, 0 AVE errors; no MCTF node on T8132 (#4105) (https://github.com/aurora-silicon/linux/issues/4105)
- ❌ **j773g** ProRes encode + decode (hardware): apple-prores 281000000.video-codec: no apple/prores-t8132-init.bin and no built-in rows, engine not used (#349) (https://github.com/aurora-silicon/aurora-installer/issues/349)
- ⚠️ **j773g** USB-C data, USB4/Thunderbolt: Rear USB-C/USB4 ports (port0..2 active partners, xHCI usb1..8 incl. 10 Gb/s SS root hubs) and front USB2 hub (05ac:800b, 480 Mb/s) work pre- and post-deep-sleep; front USB3 SuperSpeed (05ac:800c) pending linux#2683 (https://github.com/aurora-silicon/linux/pull/2683)

