# Mesa #2210 coherent SSBO and barrier regression on three GPU families

The operator tested Mesa `4d07da255f0afad2b291b58928324cc56fb44526` using Gallium overlay run `48218938460`. The mapped library SHA-256 was `986de35c303aadd8db2f4cdcc3d760ae6f5c9a15822c45de582632334fd5a057`. The GLES 3.2 compute shader exercised coherent storage-buffer writes, atomics, barriers, and divergent-lane peer reads across 64 workgroups. Tainted evidence: no. [Exact-head test report](https://github.com/aurora-silicon/mesa/pull/2210#issuecomment-7539391382)

| Host | GPU | Normal mode | Spill mode | New GPU faults |
| --- | --- | --- | --- | --- |
| J713 | G16G B0 | 4,096/4,096 | 4,096/4,096 | 0 |
| J473 | G14G B0 | 4,096/4,096 | 4,096/4,096 | 0 |
| J316s | G13S C0 | 4,096/4,096 | 4,096/4,096 | 0 |

All six arms completed without a deadlock. The trial covers the GLES compute probe. The requested Vulkan CTS runs remain separate.
