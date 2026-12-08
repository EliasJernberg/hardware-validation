# Mesa #2144 native preamble and cross-stage buffer checks

- [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/mesa/pull/2144#issuecomment-7523888570)
- Head `869c7a7adeac7026e6b3a33f920f1e129a37f308`. Fedora 45 aarch64 overlay from run 48106922726, verified checksum and loaded Vulkan driver mapping. Tainted evidence: no.

| Mac | GPU | Normal | Forced spill | New GPU faults |
| --- | --- | --- | --- | --- |
| J473, Mac mini M2 | G14G B0 | 256/256 pass | 256/256 pass | 0 |
| J700, MacBook Neo | G17P B1 | 256/256 pass | 256/256 pass | 0 |

The workload exercised branch-weighted preambles, atomic add/max/xor, and SSBO readback across compute, vertex and fragment stages. Both rows used headless GBM Zink without a reboot.
