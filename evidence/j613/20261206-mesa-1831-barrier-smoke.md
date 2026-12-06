# Mesa #1831 Vulkan barrier coverage on J613

Exact Borealis overlay `27be9fb6d68cff578d3aeb6d17224a49edd34397` passed four native ARM64 unit suites on the M3 J613. Live Vulkan synchronization passed two chained SSBO workloads, with zero and BY_REGION dependency flags, across compute, copy and host readback. A separate dynamic-rendering test passed the same-layout barrier, transfer transition and image readback with all 4,096 pixels matching. The report records zero DRM/GPU errors, faults or warnings.

[Exact J613 report](https://github.com/aurora-silicon/mesa/pull/1831#issuecomment-7451549051)
