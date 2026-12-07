# Mesa #2056 post-spill CSE rerun on J614s

The author reports a native Mesa build and Asahi compiler test run on the 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) at fdae1ccf049462f24500c744c8d48575feee9f8d. The suite reported 335 passes, three skips and zero failures, including 16/16 pressure-CSE cases. The replacement accounts for the reserved register bank when bounding common subexpression elimination.

The offline G17P corpus compiled 630/630 shaders and reported 264 fewer stack fills across 58 shaders. Two shaders gained an occupancy tier and one lost a tier. This run measured compiler behavior and offline compilation. AGX3C GPU behavior and runtime workload timings were outside this native receipt.

[Author’s exact-head test report](https://github.com/aurora-silicon/mesa/pull/2056#issuecomment-7484066879)
