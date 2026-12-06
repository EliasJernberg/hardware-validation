# J773g Mesa #1962 texture descriptor validation

The [contributor](https://github.com/aurora-silicon/mesa/pull/1962) reports a pass at exact Mesa head `b77b5468b7f945bc33a724c70a542a122f37e8d1` on J773g (M4 Mac mini, G16G B0, kernel `7.3.0-j773g-w4248`).

All seven Asahi and Borealis unit suites passed. The separate descriptor word-7 probe passed all 582 supported filtering and mipmap cases. At the reviewed head, all 746 supported Vulkan CTS cases for texture and image size, filtering, mipmaps, indexed drawing, sparse resources, and ray queries passed. The contributor reported zero GPU errors in `dmesg`.
