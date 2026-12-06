# J773g Linux #4901 ordered fragment barriers

The [contributor](https://github.com/aurora-silicon/linux/pull/4901) reports a pass at Linux head `1bd7e23f6df39807f36c0862236227c2497f52bc` on J773g (M4 Mac mini, T8132, G16G B0, kernel `7.3.0-j773g-p10+`). `DRM_IOCTL_ASAHI_GET_PARAMS` reported both the fragment-barrier and ordered fragment-barrier feature bits.

Gallium OpenGL ES 3.2 passed 500 consecutive dependent render-to-texture passes, 100 alternating framebuffer clear and blit passes, and 64 chained framebuffer blits with bit-exact results. Vulkan indexed-draw CTS passed 203 of 203 cases. The contributor reported zero GPU faults and zero errors in `dmesg`.
