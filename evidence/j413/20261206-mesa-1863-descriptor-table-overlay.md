# Mesa #1863 descriptor table integration smoke on J413 (M2, G14G B0)

The reported F45 overlay `751a08b2ea90` matches the descriptor-table C and header files at `e016a0e3795f`. It loaded without rebooting on production kernel `7.3.0-f5f6446c`. Five Vulkan clients and 16 Gallium GLES FBO draw/readback runs passed with zero GL errors and no new GPU faults. The report covers integration smoke; targeted capture/replay remains open.

[Overlay smoke report](https://github.com/aurora-silicon/mesa/pull/1863#issuecomment-7453919371)
