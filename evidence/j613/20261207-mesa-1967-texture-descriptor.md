# J613 Mesa #1967 texture descriptor validation

The [contributor](https://github.com/aurora-silicon/mesa/pull/1967) reports an exact-head trial at `1c404dc62be3f5a5eddd65841c8ac244e2d45a55` on MacBook Air J613 (T8122, G15G C0, kernel `7.3.0-1-56.202612052251-ARCH`).

The descriptor word-7 probe passed 149 sampling cases for each of five patterns, for 745 of 745 cases. With the spare word enabled, the native Vulkan suite passed 424 of 424 cases in normal mode and again with `ASAHI_MESA_DEBUG=verify`. The suite included constant LOD 0, constant LOD 1, dynamic LOD, image-size queries, and sampling across texture types, dimensions, and mip ranges. The contributor measured the constant-LOD 0 preamble at 66 bytes with the change, down from 260 bytes in the comparison build.

The reported GPU benchmark CRCs matched, all ten arm64 Asahi and Borealis unit suites passed, and the contributor observed no failed units or new GPU, IOMMU, or DART faults. This is a G15G native Vulkan suite and benchmark result. Full Vulkan CTS remains untested in this trial.
