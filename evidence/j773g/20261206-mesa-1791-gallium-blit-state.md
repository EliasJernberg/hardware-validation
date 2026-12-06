# Mesa #1791 blit and compute state on J773g

The J773g M4 Mac mini ran native EGL/GLES 3.2 with Mesa overlay `2fa45c63ef95aeab634e9295a535c618255100cd` and stock kernel `7.3.0-j773g-w4248`. The framebuffer blit and image-copy probe passed. A dispatch repeated after interleaved blits preserved the bound UBO, sampler, texture, image, and SSBO without rebinding, with matching output and no GL error. The runner reported zero GPU recoveries, removed the overlay, and verified the stock driver.

[Hardware result](https://github.com/aurora-silicon/mesa/pull/1791#issuecomment-7448120082)
