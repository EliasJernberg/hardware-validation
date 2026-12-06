# J700 Linux #3568 G17 render regression

The [J700 reporter](https://github.com/aurora-silicon/linux/pull/3568#issuecomment-7461613260) tested combined kernel `7.3.0-j700-pass11-p4848` on the MacBook Neo (T8140, G17P B1). The reporter's merge-tree comparison found matching blobs in the ten files checked against Linux #3568 head `dd70bba6c3a3a70d38140af3fcaf0dbd463e0213` on trial commit `f75d4f1e805a0384dd2b65fbd8a7cb8a4a6847ca`.

| J700 check | Reported result |
| --- | --- |
| Vulkan render, draw, compute, ray query and SSBO layout | 119 passed, 25 unsupported, zero failures or warnings |
| Vulkan sparse resources | 21 passed, 49 unsupported, zero failures or warnings |
| Live scanout | 5/5 linear, 3/3 GBM Interchange, 5/5 AVD AX12 flips |
| Suspend and resume | KWin scanout restored on plane 35 |
| Kernel health | Zero GPU faults or driver warnings across 1,339 log lines |

The reporter restored Fedora kernel `7.3.0-41.fc44.aurora.aarch64`. The report covers ordinary G17 render and display regression. It gives no observed timeout or live timeout-resample result.
