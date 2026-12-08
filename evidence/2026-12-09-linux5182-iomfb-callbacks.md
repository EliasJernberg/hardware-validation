# Linux #5182 IOMFB callback smoke on three Mac families

GX-DRAFTS tested the matched-DTB batch11 kernel `3a193465ac953362f972dba6f49ed599f3ce50b7` (`7.3.0-gxb11`). Independent GitHub readback confirmed that its second parent is `ea970320848d962c91fa1240609cc7a4f79565a6` and all eight paths changed by the PR have the exact PR blobs.

| Mac | Active display before and after s2idle | GPU smoke |
| --- | --- | --- |
| J473, M2 | External HDMI, 1920 × 1080 | vkcube 3/3 |
| J713, M4 | Built-in eDP, 2560 × 1664 | vkcube 3/3 |
| J616s, M4 Pro | Built-in eDP, 3456 × 2234 | glmark2 3/3 |

All three resumed from PMU RTC s2idle with a successful suspend counter, zero reported IOMFB callback errors before or after suspend, and zero failed units. Saved Edge `669c36d9` was restored on all three. The J473 external display remained connected throughout this test. [Owner results](https://github.com/aurora-silicon/linux/pull/5182#issuecomment-7531593179) · [Batch build](https://github.com/aurora-silicon/cloud-build/actions/runs/48117254520)
