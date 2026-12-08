# Mesa #2106 J616s AGX3B loop-unroll validation

The contributor tested Mesa head `e5dc1ce4b19aaf64273be8a661b4cee093ac414d` on J616s (M4 Pro, G17P) with kernel 7.3.0-m4.260. Across three alternating 1080p benchmark rounds, median terrain tessellation rose from 735.46 to 800.60 frames per second. The tessellation control moved from 7822.29 to 7777.23 frames per second. The run recorded zero GPU recoveries. The reported Asahi and Vulkan host suites passed 336 tests with two skips. [Exact-head report](https://github.com/aurora-silicon/mesa/pull/2106)
