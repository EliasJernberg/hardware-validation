# Aura #737 guarded Linux Stage 2 boot results

Tested Aura `0b39a10392fde9f6385d303320f2d61abe1b9e21` as Stage 2 `1.0.0b19-g0b39a103` in guarded one-shot boots. The operator verified the saved return on both Macs. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/aura/pull/737#issuecomment-7525642496)

| Mac | Trial kernel | Trial result | Saved Stage 2 return |
| --- | --- | --- | --- |
| J316s (T6000) | `f5f6446c0265` | Boot success, SELinux Enforcing, zero failed units | `1.0.0b19` on boot `3e8596c2`, boot success, zero failed units |
| J700 (T8140) | `669c36d9743b` | Boot success, internal display connected and enabled, SELinux Enforcing, zero failed units | `dev-12e72d8212bb` on boot `942c8bf9`, boot success, zero failed units |

The Windows MTP and scanout unit tests also ran, with 53 passed and 2 skipped. The two physical boots cover Linux Stage 2 on T6000 and T8140. The unit tests cover the Windows paths cited in the receipt.
