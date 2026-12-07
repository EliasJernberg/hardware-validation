# Aurora Lily #132 M4 Pro Inkling 2 GPU validation

The contributor tested Lily `df9240ffea659af64a2ca5dba22e0b2eb05914bb` on Mac16,7 with an M4 Pro 20-core G16S GPU, Mesa Borealis and kernel `7.3.0-1-56-ARCH`. The report lists the kernel release and driver family. Kernel and Mesa commit IDs were unreported. [Contributor results](https://github.com/aurora-silicon/aurora-lily/pull/132)

All 32 Inkling 2 kernel tests passed in 0.58 seconds, including the new single-tile and multi-tile Split-K regression test. Greedy chat on Inkling-2-Mini-native matched baseline `cb3f4bd` character for character at draft depths zero and three.

The same-machine ABBA comparison against `cb3f4bd` used three rounds, six samples per arm and 64 generated tokens. The table shows median decode throughput.

| Workload | Baseline tokens/s | Candidate tokens/s |
| --- | ---: | ---: |
| Depth 0, 2,048 prompt tokens | 34.10 | 34.50 |
| Depth 0, 4,096 prompt tokens | 33.60 | 33.85 |
| Depth 3, 32 prompt tokens | 43.30 | 44.00 |

The depth-three run reported 32 accepted drafts out of 94. The GPU profile at 2,048 context tokens reports total decode time of 32.016 to 31.407 ms per pass. The contributor's validation covers Borealis and the 8x8 cooperative-matrix path.
