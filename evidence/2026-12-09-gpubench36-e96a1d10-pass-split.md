# gpubench #36 native render pass split

GX-ROWS tested exact `e96a1d1015d18c05228f7bf36196a899f2c0973f` with a native aarch64 release build (binary SHA-256 prefix `f80cb8f05984`) on J616s (G16S B1), J700 (G17P B1), and J473 (G14G B0). All eight render-pass split variants passed on each GPU with exact CRCs for both output formats and zero new GPU faults. The tests used the Borealis Vulkan driver without rebooting. [Exact native receipt](https://github.com/aurora-silicon/gpubench/pull/36#issuecomment-7533781239)
