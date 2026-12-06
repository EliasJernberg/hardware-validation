# J616s Mesa #1953 narrow robust SSBO loads

The [contributor](https://github.com/aurora-silicon/mesa/pull/1953#issuecomment-7461790156) tested exact Mesa head `79ac51ea07a4476fae1baa02fd95085d979f41cb` on a J616s M4 Pro (G16S B1) after the mixed-width fix and conflict resolution.

All 268 Asahi tests passed. Live Vulkan compute readback with `robustBufferAccess2` passed for null descriptors and buffer sizes 1 through 32 bytes in all four workloads.

| Workload | Reported throughput |
| --- | ---: |
| u16x4 | 282.1 GB/s |
| u16x8 | 285.0 GB/s |
| u8x4 | 280.0 GB/s |
| u8x16 | 284.3 GB/s |
