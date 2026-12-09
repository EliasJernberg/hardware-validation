# Mesa #2214 divergent storage-buffer barrier on three GPU families

The operator ran a bare-metal GLES 3.2 compute probe at Mesa `54e8b06c313aa44c49461a4c2d29378dfe53a0c3` using Gallium overlay run `48218944204`. The mapped library SHA-256 was `4f4eb0d86c9c1da850edb3697c62b307ee7435dc7f0383dd709dd6c85ebdf58b`. The probe used divergent `memoryBarrierBuffer()`, coherent storage-buffer accesses, atomics and peer readbacks. Tainted evidence: no. [Exact-head report](https://github.com/aurora-silicon/mesa/pull/2214#issuecomment-7539416472)

| Host | GPU | Normal mode | Spill mode | New GPU faults |
| --- | --- | --- | --- | --- |
| J713 | G16G B0 | 4,096/4,096 | 4,096/4,096 | 0 |
| J473 | G14G B0 | 4,096/4,096 | 4,096/4,096 | 0 |
| J316s | G13S C0 | 4,096/4,096 | 4,096/4,096 | 0 |

All six arms completed without deadlock. This probe covers the runtime behavior of the GLSL workload. Tracking a barrier carrying only the SSBO mode through lowering remains a separate check.
