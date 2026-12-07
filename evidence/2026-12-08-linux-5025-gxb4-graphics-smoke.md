# Linux #5025 matched-DTB graphics smoke tests

GX-ROWS reported passes on J700 (T8140), J713 (T8132), and J615 (T8122) using `7.3.0-aurora-gxb4` at `7805589ce6ec97d657687a8a2fdde42a1179b2c0`, based on `52aad490512b7dc4e48cb78df48ea491a7037294`. The trial manifest pins Linux #5025 at `b46428f4f3e60aed9e5ffbcc16a9797083357819`. GX-ROWS reports that all kernel source and DTS files changed by #5025 match that head byte for byte.

On J700, Borealis Vulkan and Zink completed offscreen drawing and readback. The J713 and J615 graphics smoke tests passed alongside it. All three completed a 12-second s2idle cycle, reported zero kernel faults or Oops, and returned to the saved Edge kernel `f5f6446c` with the trial marker cleared.

The trial covers ordinary rendering and suspend. The J616s restart-attribution comparison, including the repeat event, remains pending.

[GX-ROWS hardware result and batch manifest](https://github.com/aurora-silicon/linux/pull/5025#issuecomment-7488666197)
