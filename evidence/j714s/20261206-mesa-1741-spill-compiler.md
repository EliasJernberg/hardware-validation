# Mesa #1741 M5 Pro spill compiler smoke

On J714s (M5 Pro, G17S B1), the author tested exact Mesa `b32f1857300c88b6925d1ab321856d318514abd7` with kernel `7.3.0-m5-pr67` and boot ID `96fb6ded-69b2-4612-bd32-7ce274d21875`. The headless Vulkan `rt.scene` test ran twice at depth 2 for 300 ms per run. It reported 455.5 frames/s, CRC `3d294d0e`, and zero GPU faults. [Author hardware receipt](https://github.com/aurora-silicon/mesa/pull/1741#issuecomment-7443875939).

The result covers the earlier compiler revision. The follow-up head `343f8395d42f8bf25c3bcb350cf76c695c64d5b8` has separate native rows due for AGX3C and AGX3B. [Follow-up review response](https://github.com/aurora-silicon/mesa/pull/1741#issuecomment-7444548382).

## Replacement head 343f8395

J714s (M5 Pro G17S B1) ran the same native headless Vulkan ray-tracing scene on stock `7.3.0-m5-pr67`, with the exact `343f8395d42f8bf25c3bcb350cf76c695c64d5b8` Borealis build. The result was 449.9 FPS, CRC `3d294d0e` and zero kernel GPU faults or errors. The earlier head measured 455.5 FPS with the same CRC. [Exact replacement-head report](https://github.com/aurora-silicon/mesa/pull/1741#issuecomment-7444990479).
