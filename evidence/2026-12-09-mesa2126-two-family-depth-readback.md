# Mesa #2126 native depth and stencil readback

- [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/mesa/pull/2126#issuecomment-7524470452) at `4b8eed2ec380240f2787a03409a2d12e7adb49af`.
- Fedora 45 aarch64 overlay from run 48111446503, exercised without reboot. Tainted evidence: no.

| Mac | Driver paths | Single-sample D24S8 | 4× MSAA plus resolve | Four-layer depth and stencil |
| --- | --- | --- | --- | --- |
| J473, G14G B0 | Gallium Asahi and Borealis Zink | Exact | Exact | Exact |
| J700, G17P B1 | Borealis Zink | Exact | Exact | Exact |

The tested paths produced zero new GPU faults. The outstanding review finding concerns the distinct legacy compressed depth-only dma-buf import path.

## J516s Vulkan and unit coverage

A contributor built the same exact head natively on J516s (G15S B1, OS firmware 27.2). Compression and ZLS unit groups passed 15/15. Of the 71 selected Vulkan CTS cases, 36 passed and 35 were unsupported, with zero failures, warnings or waivers. The contributor recorded zero GPU faults and kernel warnings. This adds Vulkan and unit coverage. The Gallium compressed depth-only dma-buf scenario from the open review finding was outside this run. [Exact-head J516s receipt](https://github.com/aurora-silicon/mesa/pull/2126#issuecomment-7529913082) · [Open review](https://github.com/aurora-silicon/mesa/pull/2126#pullrequestreview-6240844019)
