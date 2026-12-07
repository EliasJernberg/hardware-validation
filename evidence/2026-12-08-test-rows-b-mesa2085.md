# mesa#2085 exact-head 2-family Borealis Vulkan verification (J700 A18 Pro + J713 M4)

- **PR:** https://github.com/aurora-silicon/mesa/pull/2085
- **Exact head:** `75dbbfe99d4bd16f68bb0f9fe367925c1401c0c0`
- **Overlay run:** https://github.com/aurora-silicon/mesa/actions/runs/47885744229 (`libvulkan_asahi.so` sha256 `d4efa654714675155fb41a115d2917ed0b8a025c579f6b233d1f9b877aad2cae`, verified live `git-75dbbfe99d`)
- **PR receipt:** https://github.com/aurora-silicon/mesa/pull/2085#issuecomment-7491814273
- **Saved kernel:** `7.3.0-84734bd09c79-47817180667.1-aurora-edge` (zero reboot, SELinux `Enforcing`, 0 failed units)

| Board | GPU | Boot ID | Live `driver_info` | `gpubench-vk` (`render.light/heavy/mdi`, `compute.light`, d=1,4) | Fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `j700` | `G17P B1` (A18 Pro) | `6a2de850-3bf8-4423-83d7-9d38de3dc46b` | `git-75dbbfe99d` | PASS (`render.mdi` CRC `06f8412a`, `valid:true`) | 0 | PASS |
| `j713` | `G16G B0` (M4) | `ef89c7f4-2c7c-45e0-bee2-a66eabc0f6ce` | `git-75dbbfe99d` | PASS (`render.mdi` CRC `06f8412a`, `valid:true`) | 0 | PASS |
