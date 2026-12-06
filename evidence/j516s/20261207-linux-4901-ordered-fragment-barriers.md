# J516s Linux #4901 ordered fragment barriers

The [contributor](https://github.com/aurora-silicon/linux/pull/4901#issuecomment-7463812204) reports a pass at exact Linux head `e520aa8c18b872520d2e9cfb132bcd891115c168` on J516s (M3 Pro, T6030, G15S B1, kernel `7.3.0-m3fix-m3p153`, Mesa `338b74476241`). The GET_PARAMS ioctl reported both fragment-barrier feature bits.

Gallium OpenGL ES 3.2 produced bit-exact readbacks after 500 dependent render-to-texture passes, 100 alternating framebuffer clear and blit passes, and 64 chained framebuffer blits. Vulkan indexed-draw CTS passed 203 of 203 cases. The sparse-tile host fixture passed, and the contributor reported zero GPU faults or errors in `dmesg`.
