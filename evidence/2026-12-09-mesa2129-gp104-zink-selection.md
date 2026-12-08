# Mesa #2129 GTX 1080 default renderer selection

The owner tested exact `b4a7c2257e9c61714b486c92045f8d8d130e766e` on a
GTX 1080 GP104 eGPU over USB4 on the Lenovo Yoga x86 host. With no
driver-selection environment set, the same installation selected:

| Installation | Accelerated renderer | glmark2 build / terrain fps |
| --- | --- | ---: |
| NVK library present | Zink on NVK | 7037 / 372 |
| NVK library removed | NV134 via nvc0 | 5910 / 220 |

The split-package comparison reported no software fallback. The PR
lists a separate Nouveau-only build at `a93f465d` for the compile-time
fallback. This row measures the runtime decision on GP104.

[Exact candidate receipt](https://github.com/aurora-silicon/mesa/pull/2129)

J473 (G14G B0) and J616s (G16S B1) also ran the exact Fedora 45 ARM64
overlay. The default loader and Zink on Borealis both returned FBO readback
`[64, 128, 191, 255]` on each board, with zero new GPU faults. These runs
cover the shared loader path on Apple Silicon.

[J473 and J616s receipt](https://github.com/aurora-silicon/mesa/pull/2129#issuecomment-7521523805)
