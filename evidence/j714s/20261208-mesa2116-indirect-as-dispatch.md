# Mesa #2116 J714s acceleration-structure dispatch report

The contributor reports testing exact
`8bc46b18d9d9998fac6c82d796fd05a9b335d3dd` on a J714s M5 Pro
(G17S B1) running `7.3.0-m5-fast`. The tested `libvulkan_asahi.so`
had SHA-1 prefix `2ea3811575e3`.

| Check | Reported outcome |
| --- | --- |
| Host Asahi tests | 285 passes, including the precompiled acceleration-structure helpers |
| Native Vulkan CTS | 12,650 passes, zero failures and zero GPU faults |
| GPU time for acceleration-structure submissions in GTA V Enhanced | Average 2.40 → 1.67 ms, p95 7.72 → 3.65 ms, maximum 17.00 → 4.43 ms |
| GTA V Enhanced pass 4 | 60.63 → 72.10 FPS at 2560×1440, RT Very High |
| Longest frame times across passes 1–4 | 414–430 → 42–63 ms |

CTS covered acceleration-structure copy, compaction and serialization,
plus ray-query compaction.

[Contributor verification and benchmark report](https://github.com/aurora-silicon/mesa/pull/2116)

[Exact-head confirmation](https://github.com/aurora-silicon/mesa/pull/2116#issuecomment-7515362341)
