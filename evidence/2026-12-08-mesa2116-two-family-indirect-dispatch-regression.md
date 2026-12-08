# Mesa #2116 indirect dispatch regression on J473 and J713

GX-ROWS ran exact `8bc46b18d9d9998fac6c82d796fd05a9b335d3dd` on J473
(M2 G14G B0) and J713 (M4 G16G B0) with the Fedora 45 ARM64 Borealis
overlay from run 48048647690. The archive matched SHA-256
`0a1b218d3fc737c8a744a36bd3d4ee3e95bb16d30b8e8fa2653f694cdafc633d`.
The driver version named this source and the test process mapped the
overlay's `libvulkan_asahi.so`.

GPU-written indirect grid dimensions drove 32 chained compute
dispatches with bit-exact expected readback. The framebuffer readback
also matched. Both tests passed on both GPUs in normal and forced-spill
modes, with zero new GPU faults. The test used a userspace overlay
without a reboot.

This covers the older GPU paths. The separate J714s run covers native
M5 acceleration-structure operations.

[Exact-head overlay matrix](https://github.com/aurora-silicon/mesa/pull/2116#issuecomment-7515525486)

[J714s exact-head result](https://github.com/aurora-silicon/mesa/pull/2116#issuecomment-7515362341)
