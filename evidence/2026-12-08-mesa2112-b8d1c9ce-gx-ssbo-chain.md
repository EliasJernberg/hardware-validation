# Mesa #2112 Borealis overlay on J615, J473 and J616s

GX-ROWS tested Mesa `b8d1c9cec7bd9f8525b6578a3b89d8574570869e` with
the ARM64 Fedora 45 overlay from run `48017151328`. The overlay tarball
had SHA-256 prefix `d3933805fa09`. The operator verified `/memfd:` in
the staged library, `VK_EXT_external_memory_host` in the driver, and
the overlay's `libvulkan_asahi.so` in each test process map. The saved
kernel `7.3.0-669c36d9743b-47910677095.1-aurora-edge` stayed running.

J615 (G15G), J473 (G14G) and J616s (G16S) each passed the 32-step SSBO
chain and framebuffer readback in both normal and forced-spill modes.
Each normal run reported zero bad values and RGBA `[64,128,191,255]`.
All six runs reported zero new GPU faults. These rows cover live overlay
runtime smoke tests and extension discovery.

[Exact-head overlay test receipt](https://github.com/aurora-silicon/mesa/pull/2112#issuecomment-7510681556) · [Overlay build](https://github.com/aurora-silicon/mesa/actions/runs/48017151328)
