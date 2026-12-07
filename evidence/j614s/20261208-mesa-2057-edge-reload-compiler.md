# Mesa #2057 edge reload compiler validation on J614s

The author reports a native Asahi compiler suite run on the 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) at fb7086ac8f5c191895ec79c623f1d5c00a440a94. With assertions enabled, the suite recorded 335 passes, three skips and zero failures. The focused merge-edge case checks that the spill pass emits one fill followed by the dependent FADD.

The author also reports 630 successful offline G17P shader compiles with #2054 and #2056 stacked. The reported comparison had 4,269 fewer stack operations (1,653 spills and 2,616 fills), 2,360 fewer bytes of scratch and one fewer shader above 512 bytes of scratch. Occupancy improved on one shader, and 384 shaders improved overall in the corpus. The measurements cover native compiler tests and offline compilation. GPU execution and runtime performance were outside this run.

[Author's exact-head test report](https://github.com/aurora-silicon/mesa/pull/2057)
