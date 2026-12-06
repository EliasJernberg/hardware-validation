# J773g Mesa #1966 Gallium depth and stencil

The [contributor](https://github.com/aurora-silicon/mesa/pull/1966) reports a pass at exact Mesa head `d0385ec025b283686c4c99d7237e54a59fd81e08` on J773g (M4, T8132, G16G B0, kernel `7.3.0-j773g-w4248`). The headless EGL/GBM OpenGL ES 3.2 trial used the arm64 Mesa overlay, with the loaded library confirmed through `LD_DEBUG=libs`.

All nine framebuffer configurations passed, covering color-only, depth-only, combined depth and stencil, stencil-only, and nonstandard sizes. The suite exercised multi-pass depth store and reload and stencil-mask readback. The contributor reported zero GL errors and zero GPU errors in `dmesg`. The live result covers the G16G Gallium path.
