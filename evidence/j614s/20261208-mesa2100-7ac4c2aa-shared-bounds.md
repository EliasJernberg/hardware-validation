# Mesa #2100 on J614s

The contributor reported testing Mesa `7ac4c2aabd637459227c92da0f0eac701cbe7c7f` on a J614s M4 Pro (G17P, AGX3B). The focused `hk_bounds_lt` regression failed before the change and passed afterward. The assertions-enabled Asahi suite reported 337 passes, three skips and zero failures.

Across 781 shaders, the native compiler comparison reported 8,836 fewer instructions, 204 fewer spills, 153 fewer fills and 112 fewer bytes of scratch. The report covers native compiler tests and compilation, with no rendering result or kernel and Aura revisions specified.

[Contributor's exact-head test report](https://github.com/aurora-silicon/mesa/pull/2100)
