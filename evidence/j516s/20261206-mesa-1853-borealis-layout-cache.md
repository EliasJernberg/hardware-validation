# Mesa #1853 Borealis descriptor and pipeline cache smoke on J516s

The exact Mesa `67a0c1b7c3a22a6671f727766220340cae282b8e` Borealis Vulkan overlay loaded on the stock J516s kernel `7.3.0-f3822`. Four live runs covered descriptor layout creation, variable-count allocation and pipeline-cache round trips. The null binding-flags and immutable-sampler cases passed in all four runs. Six Vulkan pipeline-cache conformance cases also passed. The overlay was removed and no new GPU faults were reported.

[Native smoke receipt](https://github.com/aurora-silicon/mesa/pull/1853#issuecomment-7453337928)
