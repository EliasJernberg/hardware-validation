# Mac mini

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | Mac mini M1<br>`j274` T8103 | Mac mini M2<br>`j473` T8112 | Mac mini M2 Pro<br>`j474s` T6020 | Mac mini M4<br>`j773g` T8132 | Mac mini M4 Pro<br>`j773s` T6040 | Mac mini M5 Pro<br>`j873s` T6050 | Mac mini M6<br>`j873g` T8152 |
|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ |
| On the 27.2 stub (stub + system firmware upgraded) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ |
| Multiple external displays at Apple's maximum count (2 / 3 / 4 / 5 / 8 at once) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI port: native output (mode set, hot-plug) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI 8K 60 Hz / 4K 240 Hz / VRR (48 Gbps HDMI 2.1) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | [✅](https://github.com/aurora-silicon/mesa/pull/1665) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3699#issuecomment-7369521316) | ⬜ | ⬜ | ⬜ |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU Neural Accelerators (per-core matrix units, compute) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-speakers-sgv2.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Headphone jack | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| High-impedance headphones (auto 1.25 / 3 V RMS output) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi 6 GHz band (Wi-Fi 6E / 7) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi 7 (320 MHz, MLO) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Bluetooth | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thread radio (802.15.4) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Touch ID (built-in, or Magic Keyboard with Touch ID on desktops) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Secure Enclave: mailbox, secure storage, TRNG | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| USB-C power delivery: charge from any USB-C port, fast charge, power to devices | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4383) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/eaa6727bee4c2706036dd549f46f40457cb7559f/evidence/j473/20261205-m2-cpu-perf-linux-150717.txt) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU idle states (deep idle, residency) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU performance counters (perf on every core type) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Arm SME matrix unit (M4 and later) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| Memory tagging (EMTE / Memory Integrity Enforcement, M5 and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Sleep (s2idle) + wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4226) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4007) | ⬜ | ⬜ | ⬜ |
| Reboot, power off, watchdog | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Neural Engine | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-ane-hdmi-audio.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-media-parity.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| AV1 hardware decode (M3 / A18 Pro and later) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-media-parity.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4101) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | ➖ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-prores.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt / USB4 PCIe tunnelling (docks, NVMe enclosures) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt/USB4 tunnelled displays (DP over TB docks / eGPU passthrough) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt 5 (80 Gb/s, 120 Gb/s Bandwidth Boost) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ➖ |
| USB-A ports | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ➖ | ➖ | ➖ | ➖ |
| HDMI-CEC (/dev/cec0) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wired Ethernet (1 / 2.5 / 10 GbE) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wake on LAN (wake from sleep by magic packet) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync-rows.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| NFC (Stockholm SPMI) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | [✅](https://browser.geekbench.com/v6/cpu/19558809) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | [⚠️](https://github.com/aurora-silicon/linux/issues/4390) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

31 of 331 applicable cells working (4 not applicable).

## Not working / partial

- ⚠️ **j473** Wi-Fi: brcmfmac scans 14 APs; not associated here (this Mac runs on Ethernet). 12-05 BOARD-SYNC: receipt predates nightly 1675a623; a re-test needs association (this Mac runs on Ethernet; 12-05 wld0 not associated) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ⚠️ **j473** Bluetooth: controller powered, scan sees 42 devices; no pairing in this check. 12-05 BOARD-SYNC: receipt predates nightly 1675a623; a re-test needs a pairing row (12-05 scan sees devices on 1675a623) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ⚠️ **j473** Power profiles (low power / balanced / performance, macOS-like budgets): Stub 27.2. Repeated on saved Fedora 45 default: stock ppd 0.30-4 accepts Power Saver, but apple-clpc stays balanced with CPU maxima 2424000/3204000 kHz. Performance is absent from D-Bus. Balanced restored. Retest with shipped Aurora ppd; T8112 GPU leg tracked separately in linked issue. (https://github.com/aurora-silicon/linux/issues/4383)
- ❌ **j473** Deep sleep (SoC off) + wake: main 1675a623 + LAB notes: commit completes (note 0x7c), never wakes, WD2 60 s reset; stays s2idle by default (https://github.com/aurora-silicon/linux/issues/4226)
- ⚠️ **j473** JPEG encode + decode (hardware): hardware JPEG encode (v4l2jpegenc) rc 0, valid 640x360 MJPEG; both apple-jpeg nodes are encoders, no hardware decode (linux#4101) (https://github.com/aurora-silicon/linux/issues/4101)
- ⚠️ **j473** Geekbench 6 GPU (Vulkan + OpenCL): GB 6.7.1 Vulkan ok on default Mesa d4ad4a4dce (7003049) + gpubench VK/GL + vkQuake 1.37 (135-140 fps raster / 102-110 fps ray_query) + mesa#1654/#1655 A/B (0 GPU faults). OpenCL 12-05: GB6 'OpenCL is not available': rusticl (mesa-aurora 26.3.0-30 on this Mac) lists no asahi device even with RUSTICL_ENABLE=asahi (llvmpipe works); the repo has -38 pending here, re-test after the update (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261205-board-sync-rows.log). Firmware 27.2 stock-kernel render baseline on Borealis f91845658e1a: 16/16 verified Vulkan rows, zero GPU faults. render.light (tri, depth 4, P-core): 22.6 / 25.2 µs submit CPU and 170.3 / 242.3 µs median GPU gap across the two runs. (https://github.com/aurora-silicon/linux/issues/4390)
- ❌ **j773g** Deep sleep (SoC off) + wake: refused on main: no ANS PCIe windows (#4007), no display-power on dcpext0/1 (https://github.com/aurora-silicon/linux/pull/4007)

