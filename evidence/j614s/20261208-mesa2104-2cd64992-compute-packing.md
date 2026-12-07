# Mesa #2104 on J614s

The contributor reported running Mesa `2cd649923b549a43170a4989f1620a84eeeb2dfa` on a J614s 14-inch MacBook Pro with M4 Pro (G17P, AGX3B). The build used release mode with assertions and tests enabled.

A Vulkan submission alternated three compute command buffers with one empty and one barrier-only command buffer. Mesa packed all five buffers into one GPU command. All 50 native iterations passed with zero mismatches across 4,096 checked elements per iteration. The packet cache was reused on iterations 2–50.

The contributor separately reported the local Asahi test suite at 338 passed, zero failed, and three skipped.

[Contributor exact-head hardware report](https://github.com/aurora-silicon/mesa/pull/2104)
