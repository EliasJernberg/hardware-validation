# Linux #5199 native DCP checker verification

[Exact-head test receipt](https://github.com/aurora-silicon/linux/pull/5199#issuecomment-7527725166)

GX-ROWS tested commit `b6b8c53e6574719de44ab0d6875b538405df1ff2` on Fedora 45 aarch64 with Python 3.15.2. The sparse source archive SHA-256 begins with `c3f31365cd6da361`.

| Board | SoC | Running kernel commit | Python compile | Checker fixtures | Negative controls caught |
| --- | --- | --- | --- | --- | --- |
| J316s | T6000 | `f5f6446c0265` | Pass | Pass | 4/4 |
| J473 | T8112 | `669c36d9743b` | Pass | Pass | 4/4 |
| J700 | T8140 | `669c36d9743b` | Pass | Pass | 4/4 |

The buildbox control also passed. The native runs exercised the checker and synthetic fixtures on the saved Linux boots without rebooting. This records host-tool behavior. The receipt omits the running Aura versions.
