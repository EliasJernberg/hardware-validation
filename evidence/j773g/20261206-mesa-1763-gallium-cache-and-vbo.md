# Mesa #1763 Gallium shader-cache recovery and vertex binding on J773g

DjDeveloperr reports that the exact `6a78b35fab42c8a9130e8ce00cbf1abbaaa34ecb` Gallium overlay (tree `b4553e56165a98d7e3007d08f3ee8a4c277bc8ff`) ran on the M4 J773g with G16G B0. The stock kernel `7.3.0-j773g-w4248` stayed running throughout. The candidate rejected the invalid cache entry and recompiled successfully on both runs, with zero mismatches across 16 compute outputs.

The valid cold and warm cache controls retained the expected compute and framebuffer results, the vertex binding draw completed with no GL error, and the eight GL 4.6 CTS vertex and compute cases passed. Loaded candidate Gallium SHA-256 `7cf4e8029e317b6dce254c05daa691c737013a9fdeb2e4f46517033b1295cc29`. The PR records the additional size and geometry handling as host coverage. [PR and native hardware report](https://github.com/aurora-silicon/mesa/pull/1763).
