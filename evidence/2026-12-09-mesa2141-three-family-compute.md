# Mesa #2141 three-family compute scheduling checks

- PR https://github.com/aurora-silicon/mesa/pull/2141
- Exact head `45219e5fcfb091eb64110f1132fa5ae7d52b689b`. Fedora 45 aarch64 overlay from run 48098419111. The checksum manifest and loaded Vulkan driver path were verified.
- GX-ROWS tested headless GBM Zink without rebooting on 2026-12-09 AEDT. Tainted evidence: no.

| Mac | GPU | Normal | Forced spill | New GPU faults |
| --- | --- | --- | --- | --- |
| J713, MacBook Air M4 | G16G B0, direct AGX3B target | 256/256 pass | Existing register-allocation limit, `VK_ERROR_UNKNOWN` | 0 |
| J700, MacBook Neo | G17P B1 | 256/256 pass, including the two-binding SSBO and explicit-LOD texture variant | Candidate and shipped baseline reached the same register-allocation limit. Candidate scratch 16 B, baseline 60 B. | 0 |
| J473, Mac mini M2 | G14G B0 | 256/256 pass | 256/256 pass, including the two-binding SSBO and explicit-LOD texture variant | 0 |

The focused workload combined a four-iteration loop, SSBO reads, explicit-LOD texture reads and image loads.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/mesa/pull/2141#issuecomment-7522741490)
