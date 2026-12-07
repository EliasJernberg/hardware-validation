# gpubench#32 exact-head 2-family Borealis Vulkan verification (J713 M4 + J700 A18 Pro)

- **PR:** https://github.com/aurora-silicon/gpubench/pull/32
- **Exact head:** `4144320cd03fb8548a481084bf1ec8c261ce416f` (archive sha256 `c71298c374513817f157eb34fac05153739a2281b01a6e4a9d445f96dcbd2649`)
- **Binary:** `gpubench-vk` aarch64 sha256 `96d3ec76193fb21722eb106dfa7cdbc87206c70c62e34c1b2e05ea260feb61b8` (68 SPIR-V modules)
- **PR receipt:** https://github.com/aurora-silicon/gpubench/pull/32#issuecomment-7486893807
- **Saved kernel:** `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (zero reboot, SELinux `Enforcing`, 0 failed units)

| Board | GPU | Boot ID | `render.ts_query_passes` | `render.dx11_draws` | `render.tiny_passes` | Controls (`render/compute.light`) | Fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `j713` | `G16G B0` (M4) | `66abb8af-2ecc-4069-8c8f-2d70ab7fa536` | PASS (`781eb20b`, 354.61 us) | PASS (`30a40a95`, 516.53 us) | PASS (`fe69feae`, 1724.14 us) | PASS | 0 | PASS |
| `j700` | `G17P B1` (A18 Pro) | `bb1748ac-1149-42ba-92f1-9b5a0d6f7cd5` | PASS (`781eb20b`, 414.59 us) | PASS (`30a40a95`, 603.86 us) | PASS (`fe69feae`, 1184.83 us) | PASS | 0 | PASS |
