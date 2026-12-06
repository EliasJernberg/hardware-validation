# Vane #42 H16 and H17 quantized convolution tests

The [author](https://github.com/aurora-silicon/vane/pull/42) reports
testing `3a1dc3b0adbf90d63b19c956204ab385b49f2c31` on M4 Air H16
and M5 Air H17. In strict-verified mode, runner output matched
sim-hwx byte for byte for pal4 1x1 GELU (8192 bytes), int8 3x3 SiLU
(4096 bytes), and pal8 1x1 exp (4096 bytes). The reported kernel
journals were clean. The PR identifies product families and chip
generations.
