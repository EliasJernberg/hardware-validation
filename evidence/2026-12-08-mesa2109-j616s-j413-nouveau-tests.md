# Mesa #2109 native nouveau unit tests on J616s and J413

[Pull request](https://github.com/aurora-silicon/mesa/pull/2109) · [GX-ROWS native result](https://github.com/aurora-silicon/mesa/pull/2109#issuecomment-7507244332)

Source revision `d9f71139d0884158361d988ac5c3cb1ec6ed84c5` was built on Fedora 45 `aarch64` with GCC 16.2.1 and libdrm 2.4.134. Both Macs ran the saved `7.3.0-669c36d9743b-47910677095.1-aurora-edge` kernel.

| Mac | SoC | debugoptimized | release (NDEBUG) |
| --- | --- | --- | --- |
| J616s | T6040 | 7/7 nouveau unit cases passed | 7/7 nouveau unit cases passed |
| J413 | T8112 | 7/7 nouveau unit cases passed | 7/7 nouveau unit cases passed |

This result covers native build and mocked nouveau hot-unplug and buffer-rewind tests. The physical NVIDIA eGPU test on J473 remains pending.
