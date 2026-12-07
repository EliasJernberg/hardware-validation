# Mesa #2056 post-spill CSE compiler check on J614s

The author reports a native build and Asahi compiler test run on a 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) at 1a5968112a87555061c479d7cf318175f0cf69e6. The suite reported 335 passes and three skips, including 15/15 pressure-CSE tests.

The offline G17P corpus compiled 630/630 shaders and reported 264 fewer stack fills across 58 shaders. Two shaders gained one occupancy tier and one lost a tier. This receipt covers compiler execution and offline compilation on an AGX3B Mac. AGX3C behavior and GPU workload timings were outside the run.

[Author’s exact-head test report](https://github.com/aurora-silicon/mesa/pull/2056)
