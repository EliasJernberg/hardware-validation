# Mesa #2145 native spill-budget regression

Native verification used Mesa `806813e3ba69bb0ef30f6857ab449e7e02e812ce` from Fedora 45 overlay build `48115040795`, with checksums verified, without reboot. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/mesa/pull/2145#issuecomment-7525113576)

| Mac | Driver paths | High-register-pressure loop | Masked texture and image loads | New GPU faults |
| --- | --- | --- | --- | --- |
| J473 (G14G B0) | Gallium Asahi and Borealis Zink | 256/256 vectors in each mode and driver | 256/256 in each mode on Borealis | 0 |
| J616s (G16S B1) | Borealis Zink | 256/256 vectors in each mode | 256/256 in each mode | 0 |
| J700 (G17P B1) | Borealis Zink | 256/256 vectors in each mode | 256/256 in each mode | 0 |

Each mode means default compilation or forced spilling via `AGX_MESA_DEBUG=spill`. The forced-spill masked-load test had returned `VK_ERROR_UNKNOWN` on the G16S baseline.
