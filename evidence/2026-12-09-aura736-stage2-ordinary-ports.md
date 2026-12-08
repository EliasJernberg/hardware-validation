# Aura #736 ordinary PCIe ports on Stage 2

The guarded one-shot trial tested Aura `ffd7c27169b76de86716a1ca6e09973389cd9569` as Stage 2 `1.0.0b20-gffd7c271`, using kernel `669c36d9743b`. The J713 PCIe power FDT contract unit test also passed. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/aura/pull/736#issuecomment-7524828465)

| Mac | Trial boot | Observations | Saved Stage 2 restore |
| --- | --- | --- | --- |
| J616s (T6040) | `2dc95ba5` | Wi-Fi and Thunderbolt interfaces up, internal display connected, zero kernel errors or failed units | `eeaebbf0`, boot success, zero failed units |
| J700 (T8140) | `9ddd08c0` | Wi-Fi interface up, internal display connected, zero kernel errors or failed units | `eb1cdf0c`, boot success, zero failed units |

Both machines ran SELinux enforcing and restored saved Aura `dev-12e72d8212bb`. These observations cover the tested ports and both saved-boot returns.
