# Mesa #1813 storage texel robustness on J775D

On J775D M5 Ultra, exact `a4303d5a45ddb7ee5714bacff118c7a38c6d0878` on its own base passed Vulkan robustness2 storage texel cases 7,200/7,200, sparse texel cases 36/36 and shader-access storage texel cases 2,400/2,400, with no failed units or new kernel errors. The reporter used Zink for GL, so native Gallium is outside this result.

The separate descriptor-buffer run stacked with the G17D capabilities branch passed the graphics ray-generation case five times on each die, plus the 429-case robustness group.

[Contributor exact and stacked results](https://github.com/aurora-silicon/mesa/pull/1813)
