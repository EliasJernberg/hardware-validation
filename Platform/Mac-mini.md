# Mac mini

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | Mac mini M1<br>`j274` T8103 | Mac mini M2<br>`j473` T8112 | Mac mini M2 Pro<br>`j474s` T6020 | Mac mini M4<br>`j773g` T8132 | Mac mini M4 Pro<br>`j773s` T6040 | Mac mini M5 Pro<br>`j873s` T6050 | Mac mini M6<br>`j873g` T8152 |
|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-edge-c12061903-76e60a8c.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| On the 27.2 stub (stub + system firmware upgraded) | [✅](https://github.com/aurora-silicon/aurora-installer/pull/333) | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4507#issuecomment-7441559997) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Multiple external displays at Apple's maximum count (2 / 3 / 4 / 5 / 8 at once) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI port: native output (mode set, hot-plug) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI 8K 60 Hz / 4K 240 Hz / VRR (48 Gbps HDMI 2.1) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-edge-c12061903-76e60a8c.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ➖ | ➖ | ➖ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| GPU Neural Accelerators (per-core matrix units, compute) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-speakers-sgv2.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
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
| Sleep (s2idle) + wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-edge-c12061903-76e60a8c.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4226) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Reboot, power off, watchdog | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-boot-nvram.log) | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Neural Engine | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-ane-hdmi-audio.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/4523#issuecomment-7441485183) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| AV1 hardware decode (M3 / A18 Pro and later) | ➖ | ➖ | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-media-parity.log) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4105) | ⬜ | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261206-jpeg-decode-stock.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-prores.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/f0582530f62170490974d510930638ae223d6040/evidence/j473/20261205-stock-wifi-usb.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt / USB4 PCIe tunnelling (docks, NVMe enclosures) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External GPU acceleration over Thunderbolt / USB4 (every Mac with Thunderbolt) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt/USB4 tunnelled displays (DP over TB docks / eGPU passthrough) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt 5 (80 Gb/s, 120 Gb/s Bandwidth Boost) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ➖ |
| USB-A ports | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ➖ | ➖ | ➖ | ➖ |
| HDMI-CEC (/dev/cec0) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wired Ethernet (1 / 2.5 / 10 GbE) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Wake on LAN / WLAN (magic packet over Ethernet, or Wi-Fi on Macs without Ethernet) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync-rows.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| NFC (Stockholm, Apple Pay controller on SPMI) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/pull/4659) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-m2-cpu-perf-memory-163655.txt) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log) | ⬜ | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19558809) | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19564319) | ⬜ | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | [✅](https://browser.geekbench.com/v6/compute/7006139) | ⬜ | [✅](https://browser.geekbench.com/v6/compute/7006193) | ⬜ | ⬜ | ⬜ |

64 of 339 applicable cells working (3 not applicable).

## Not working / partial

- ⚠️ **j473** Headphone jack: plays and detects, but mono, no auto-switch, inline buttons dead (#4678) (https://github.com/aurora-silicon/linux/issues/4678)
- ⚠️ **j473** Power profiles (low power / balanced / performance, macOS-like budgets): Stub 27.2. Signed Fedora ppd .aurora1 and power-budget -10: all three desktop profiles reach apple-clpc; Power Saver lowers E/P ceilings to 2004000/1968000 kHz. GPU PP1b 2160p fill medians: Balanced 8.654 W, Power Saver 8.650 W, Balanced 8.699 W. T8112 GPU cap absent from DT. Balanced restored. (https://github.com/aurora-silicon/linux/issues/4383)
- ❌ **j473** Deep sleep (SoC off) + wake: Stub 27.2. Prior diagnostic one-shot at 866a4a28 (1675a623 plus PMU trace notes, deep enabled in its own DTB) reaches the end of the commit, never wakes, and resets on WD2. Saved nightly continues to use s2idle. (https://github.com/aurora-silicon/linux/issues/4226)
- ⚠️ **j473** NFC (Stockholm, Apple Pay controller on SPMI): Stub 27.2. Live ADT: Stockholm (nfccModel 0xd2) at USID 8 on aop-spmi1, IRQs 176-182, VEN gP0f. Saved/Edge kernels: node uses the driver-less apple,spmi-nfc binding (unbound). linux#4659 head f85a227b one-shot: apple-stockholm binds 3-08 (follower ID 0x18 = 0x10|USID, IRQ base accepted), but the NCI identity read times out (-110) and VEN is parked off; no nfc device yet. (https://github.com/aurora-silicon/linux/pull/4659)
- ⚠️ **j773g** GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader): Mesa 3537e239207: VK_KHR_ray_query + VK_KHR_acceleration_structure + VK_KHR_ray_tracing_pipeline working (gpubench rt.rays 598.6 Mrays/s / 1383.0 Mrays/s GPU, rq.stress 89.0M rays 0 errors); VK_EXT_mesh_shader not yet exposed on G16G (kernel g16/params.rs omits DRM_ASAHI_FEATURE_RENDER_MESH_OUTPUT) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log)
- ⚠️ **j773g** Boot NVRAM: set startup disk, reboot to macOS / recovery: /dev/mtd2 nvram present, asahi-nvram read returns 37 variables; startup-disk write and reboot to macOS/recovery not exercised (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j773g/20261206-board-sync.log)
- ⚠️ **j773g** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: direct V4L2 on /dev/video15 (apple-ave): H.264 10/10 frames 51.43 dB PSNR, HEVC 10/10 frames 56.23 dB PSNR, 0 AVE errors; no MCTF node on T8132 (#4105) (https://github.com/aurora-silicon/linux/issues/4105)

