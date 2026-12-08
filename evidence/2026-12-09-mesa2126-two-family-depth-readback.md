# Mesa #2126 native depth and stencil readback

- [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/mesa/pull/2126#issuecomment-7524470452) at `4b8eed2ec380240f2787a03409a2d12e7adb49af`.
- Fedora 45 aarch64 overlay from run 48111446503, exercised without reboot. Tainted evidence: no.

| Mac | Driver paths | Single-sample D24S8 | 4× MSAA plus resolve | Four-layer depth and stencil |
| --- | --- | --- | --- | --- |
| J473, G14G B0 | Gallium Asahi and Borealis Zink | Exact | Exact | Exact |
| J700, G17P B1 | Borealis Zink | Exact | Exact | Exact |

The tested paths produced zero new GPU faults. The outstanding review finding concerns the distinct legacy compressed depth-only dma-buf import path.
