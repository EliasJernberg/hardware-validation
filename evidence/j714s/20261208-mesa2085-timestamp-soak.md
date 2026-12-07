# Mesa #2085 J714s render-packing soak

The contributor reported a headless GTA V Enhanced benchmark on J714s (M5 Pro, G17S B1) at 2560 × 1440. Five-pass runs produced zero GPU faults. The report identifies the tested Mesa changes as `775dce3d8c0` and `6238b61942f` in the `ws40` soak.

This result covers the contributor’s combined soak. The report does not establish a match between that build and PR head `75dbbfe99d4bd16f68bb0f9fe367925c1401c0c0` or quantify how often leading timestamps stayed in a render pass.

[Contributor’s benchmark report](https://github.com/aurora-silicon/mesa/pull/2085)
