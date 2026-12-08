# Mesa #2103 chained SSBO test on J700, J713 and J615

GX-ROWS exercised Mesa `abc1d47612e2ffa328284b072c82c0b5557b4a70` using the ARM64 Fedora 45 overlay from run `48003618894`, with archive SHA-256 prefix `cc5d57009342`. The operator confirmed the staged overlay library in each process map. The machines ran saved kernel `7.3.0-669c36d9743b-47910677095.1-aurora-edge` throughout.

J700 (G17P), J713 (G16G) and J615 (G15G) each passed the 32-dispatch SSBO read-modify-write chain and framebuffer readback in normal and forced-spill modes. All six runs reported zero bad values and zero new GPU faults. J700 was the direct G17P target.

[Native chained SSBO report](https://github.com/aurora-silicon/mesa/pull/2103#issuecomment-7508616003) · [Overlay build](https://github.com/aurora-silicon/mesa/actions/runs/48003618894)
