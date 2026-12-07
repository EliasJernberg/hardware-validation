# Mesa #2052 compiler validation on J614s after the retry fix

The author rebuilt Mesa at 30ce60d0fa7f33432368588db2d12fd596b2ae04 on a 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) after making the retry require texture operations and zero scratch for AGX3B compute. The native Asahi suite reported 335 passes, three skips and zero failures, including 16/16 focused compiler tests.

The offline corpus compiled all 630 shaders in 44.3 seconds on each side. Two texture-compute shaders gained one occupancy tier, with zero occupancy drops or spill/scratch regressions. This receipt covers native compiler execution and offline compilation. GPU workload timing was outside the run.

[Author’s exact-head rerun](https://github.com/aurora-silicon/mesa/pull/2052#issuecomment-7483359947)
