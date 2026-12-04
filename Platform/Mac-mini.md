# Mac mini

[Back to the board](../README.md) · [All features](../Features.md)

✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

| Feature | Mac mini M1<br>`j274` T8103 | Mac mini M2<br>`j473` T8112 | Mac mini M2 Pro<br>`j474s` T6020 | Mac mini M4<br>`j773g` T8132 | Mac mini M4 Pro<br>`j773s` T6040 | Mac mini M5 Pro<br>`j873s` T6050 | Mac mini M6<br>`j873g` T8152 |
|---|---|---|---|---|---|---|---|
| Boot to desktop (default cmdline) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ |
| On the 27.2 stub (stub + system firmware upgraded) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/fleet/20261204-stub-versions.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| External display (USB-C/TB/HDMI) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ |
| External displays at Apple's maximum count for the chip (2 / 3 / 4 / 5 / 8 at once) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI port: native output (mode set, hot-plug) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| HDMI 8K 60 Hz / 4K 240 Hz / VRR (48 Gbps HDMI 2.1) | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Audio over HDMI / DisplayPort (incl. multichannel) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU full clocks + GL/Vulkan | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3699#issuecomment-7369521316) | ⬜ | ⬜ | ⬜ |
| GPU hardware ray tracing + mesh shading (Vulkan ray query / mesh shader) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| GPU Neural Accelerators (per-core matrix units, compute) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Speakers (speakerguardd v2) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Headphone jack | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| High-impedance headphones (auto 1.25 / 3 V RMS output) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi 6 GHz band (Wi-Fi 6E / 7) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wi-Fi 7 (320 MHz, MLO) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Bluetooth | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thread radio (802.15.4) on Apple N1 | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Keyboard, trackpad, Force Touch | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Touch ID (built-in, or Magic Keyboard with Touch ID on desktops) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Secure Enclave: mailbox, secure storage, TRNG | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| SMC: sensors/thermals, fans, AC adapter, lid + power button, RTC wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| USB-C power delivery: charge from any USB-C port, fast charge, power to devices | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Power profiles (low power / balanced / performance, macOS-like budgets) | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU frequency scaling (all clusters reach max, idle down) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU idle states (deep idle, residency) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU performance counters (perf on every core type) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Arm SME matrix unit (M4 and later) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| Memory tagging (EMTE / Memory Integrity Enforcement, M5 and later) | ➖ | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ |
| Sleep (s2idle) + wake | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | [✅](https://github.com/aurora-silicon/linux/pull/3629#issuecomment-7362265408) | ⬜ | ⬜ | ⬜ |
| Deep sleep (SoC off) + wake | ⬜ | [❌](https://github.com/aurora-silicon/linux/issues/4226) | ⬜ | [❌](https://github.com/aurora-silicon/linux/pull/4007) | ⬜ | ⬜ | ⬜ |
| Reboot, power off, watchdog | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Boot NVRAM: set startup disk, reboot to macOS / recovery | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Internal NVMe storage (ANS): throughput, TRIM, flush across sleep | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Neural Engine | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video decode (AVD: H.264/HEVC/VP9; AV1 on its own row) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| AV1 hardware decode (M3 / A18 Pro and later) | ➖ | ➖ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ |
| Video encode (AVE: H.264/HEVC) + MCTF pre-filter | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| JPEG encode + decode (hardware) | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| ProRes encode + decode (hardware) | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware scaler / colour converter (M2M) | ⬜ | [⚠️](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| USB-C data, USB4/Thunderbolt | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt / USB4 PCIe tunnelling (docks, NVMe enclosures) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Thunderbolt 5 (80 Gb/s, 120 Gb/s Bandwidth Boost) | ➖ | ➖ | ➖ | ➖ | ⬜ | ⬜ | ➖ |
| USB-A ports | ⬜ | ⬜ | ⬜ | ➖ | ➖ | ➖ | ➖ |
| HDMI-CEC (/dev/cec0) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wired Ethernet (1 / 2.5 / 10 GbE) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Wake on LAN (wake from sleep by magic packet) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Hardware AES crypto engine (apple-aes) | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| NFC (Stockholm SPMI) | ⬜ | ➖ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| CPU identification (CPU-X, the Linux CPU-Z): cores, clusters, max clocks | ⬜ | [✅](https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 CPU (single / multi) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |
| Geekbench 6 GPU (Vulkan + OpenCL) | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ |

16 of 325 applicable cells working (3 not applicable).

## Not working / partial

- ⚠️ **j473** Wi-Fi: brcmfmac scans 14 APs; not associated here (this Mac runs on Ethernet) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ⚠️ **j473** Bluetooth: controller powered, scan sees 42 devices; no pairing in this check (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ⚠️ **j473** Power profiles (low power / balanced / performance, macOS-like budgets): power-profiles D-Bus answers (balanced); per-profile budgets not verified (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ❌ **j473** Deep sleep (SoC off) + wake: main d6e13dec + #3786 + #4207, own DTB via aura-try, 27.2: commit hangs -> 60 s watchdog reset 4/4; s2idle works (https://github.com/aurora-silicon/linux/issues/4226)
- ⚠️ **j473** Video encode (AVE: H.264/HEVC) + MCTF pre-filter: H.264 enc 55.4 dB; HEVC enc 43.2 dB aligned but 62 frames for 60 inputs (duplicate pts) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ⚠️ **j473** JPEG encode + decode (hardware): apple-jpeg encode 39.5 dB; both nodes encode-only, no hardware JPEG decode (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ⚠️ **j473** Hardware scaler / colour converter (M2M): apple-scaler converts but keeps 640x360 (no downscale yet: linux#4165) (https://github.com/aurora-silicon/hardware-validation/blob/main/evidence/j473/20261204-checks.log)
- ❌ **j773g** Deep sleep (SoC off) + wake: refused on main: no ANS PCIe windows (#4007), no display-power on dcpext0/1 (https://github.com/aurora-silicon/linux/pull/4007)

