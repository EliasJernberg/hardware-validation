# Mesa #1828 HAL200 draw-state smoke on J773g

DjDeveloperr reports an exact-head Borealis smoke test for Mesa `3f672a8ccb1091a4664da4e47b185493f8451c0e` on the J773g M4 Mac mini (T8132, G16G B0). The machine stayed on kernel `7.3.0-j773g-w4248` with a temporary Vulkan ICD overlay. The built `libvulkan_asahi.so` matched SHA-256 `6537447495a40a81226cf938e9bebba200f992d374a288425270039da5867580`, and loader tracing confirmed that it was used.

The Vulkan device and feature probe passed. The depth-1 chain compute, convolution and deferred-render jobs passed at 232.6 µs, 729.9 µs and 477.3 µs respectively. GPU error counts were unchanged, with zero recoveries and hang kills. The stock ICD was unchanged and the temporary overlay was removed. This run covers normal Vulkan draw-state and compute/render paths. The framebuffer-edge case and malformed inputs were exercised by host unit tests.

[Exact-head hardware report](https://github.com/aurora-silicon/mesa/pull/1828#issuecomment-7451603235)
