# Mesa #2215 dense-texture compute regression on J616s and J473

The operator tested Mesa `665a0f18212a1394ef8c08917b777b89e7ad0817` with Gallium overlay run `48218471570`. The mapped library SHA-256 was `e3a3dfb0b08d3228da875c67d6dd4ee3652526015273f6246223449934c810eb`. A headless GLES 3.2 shader used 64 texture operations per invocation in a nested loop. Both J616s (G16S B1) and J473 (G14G B0) matched all 4,096 outputs in normal and spill modes, with zero new GPU faults. Tainted evidence: no. [Exact-head overlay result](https://github.com/aurora-silicon/mesa/pull/2215#issuecomment-7539176651)

These two GPUs cover regression alongside the J716c M5 Max CTS result. [J716c CTS](mesa-2215-665a0f18-j716c-remat-cts.md)
