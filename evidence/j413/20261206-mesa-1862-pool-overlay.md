# Mesa #1862 pool integration smoke on J413 (M2 Air, T8112, G14G B0)

The contributor verified that both pool source files in F45 overlay `751a08b2ea90` match PR head `feb9163e62dcf2b116ea71e25d78265d0b706a33`. The overlay loaded without a reboot on production kernel `7.3.0-f5f6446c`. Five fresh Vulkan clients and 16 Gallium GLES FBO draw/readbacks passed. The readback was `[0, 255, 64, 255]` with zero GL errors. Kernel error and GPU fault deltas were zero, SELinux was enforcing, and no units failed. The receipt covers combined-overlay integration smoke.

Local traces: `traces/gpu/20261206-mac-j316s-mbatch12-j413/`.

[Contributor hardware receipt](https://github.com/aurora-silicon/mesa/pull/1862#issuecomment-7453919142)
