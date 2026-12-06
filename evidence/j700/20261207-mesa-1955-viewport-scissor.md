# J700 Mesa #1955 native Vulkan viewport and scissor trial

The [contributor](https://github.com/aurora-silicon/mesa/pull/1955#issuecomment-7462934178) reports a pass at exact Mesa head `58e01e01b595d63ec1c5ab700f0db19f909fc96a` on MacBook Neo J700 (A18 Pro, G17P B1, aarch64, kernel `7.3.0-7-1-ARCH`).

The Asahi suite passed 268 of 268 tests. `hk-cpu-upload-bench 100` passed its G17P viewport/scissor and base-instance correctness cases. The live Vulkan fast direct-draw and bind-tail state-change tests passed, as did all ten multi-viewport blend subcases.

In the P-core draw-state microbenchmark, viewport updates measured 69.7 ns per draw minimum and 74.8 ns per draw median. The reported plain and base-instance results were 8.7 ns and 25.0 ns per draw, respectively.
