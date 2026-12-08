# Aura #737 guarded Linux Stage 2 boot results

Tested Aura `0b39a10392fde9f6385d303320f2d61abe1b9e21` as Stage 2 `1.0.0b19-g0b39a103` in guarded one-shot boots. The operator verified the saved return on both Macs. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/aura/pull/737#issuecomment-7525642496)

| Mac | Trial kernel | Trial result | Saved Stage 2 return |
| --- | --- | --- | --- |
| J316s (T6000) | `f5f6446c0265` | Boot success, SELinux Enforcing, zero failed units | `1.0.0b19` on boot `3e8596c2`, boot success, zero failed units |
| J700 (T8140) | `669c36d9743b` | Boot success, internal display connected and enabled, SELinux Enforcing, zero failed units | `dev-12e72d8212bb` on boot `942c8bf9`, boot success, zero failed units |

The Windows MTP and scanout unit tests also ran, with 53 passed and 2 skipped. The two physical boots cover Linux Stage 2 on T6000 and T8140. The unit tests cover the Windows paths cited in the receipt.

## Replacement head b26daa2e

GX-ROWS built Aura `b26daa2ebe8f82d8e911839be472bcbb5ce94add` as `1.0.0b19-gb26daa2e` with artifact SHA-256 prefix `e9a1a1c43d0e01f7`. The J514s route, T6030 display and PCIe, and Windows MTP and scanout tests returned 57 passes, two skips and zero failures.

The replacement booted as Stage 2 in guarded one-shots on J700 with Linux `669c36d9743b` and J316s with Linux `f5f6446c0265`. Both passed with enforcing SELinux and zero failed units. Each returned to its saved Stage 2 with no trial marker and zero failed units. These are Linux non-regression boots. The native J514s Windows boot remains open. [Exact replacement-head receipt](https://github.com/aurora-silicon/aura/pull/737#issuecomment-7528816473)
