# J516s Mesa #1976 G15S texture descriptor

The [contributor's hardware table](https://github.com/aurora-silicon/mesa/pull/1976) identifies Mesa `483d687326248c19ac6fc305b7616d369c8c45bb` on the J516s M3 Pro (T6030, G15S B1, kernel `7.3.0-f3822`, OS firmware 27.2).

All 860 Vulkan sampling checks passed across five probe patterns. With the descriptor word enabled, all 497 Vulkan texture and image cases passed in each of normal and verify modes. Native GPU benchmark CRCs matched and the report records zero new GPU, IOMMU or DART faults.

The ten targeted Asahi/Borealis unit suites also passed. This receipt covers the tested G15S configuration.
