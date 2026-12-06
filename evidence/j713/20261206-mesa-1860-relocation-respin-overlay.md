# Mesa #1860 respin overlay smoke on J713 (M4, G16G B0)

The owner loaded combined overlay `f758d1cfd390` without rebooting on Fedora 45 with kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. The overlay's compute-program source matches #1860 head `b09dbd033043`.

Five new Vulkan clients passed. Gallium GLES transform feedback, point-size and mip PBE smoke passed, with zero GL errors and no new GPU faults. Targeted AGX3 imageblock and relocation execution remains open.

[Overlay receipt](https://github.com/aurora-silicon/mesa/pull/1860#issuecomment-7453777682)
