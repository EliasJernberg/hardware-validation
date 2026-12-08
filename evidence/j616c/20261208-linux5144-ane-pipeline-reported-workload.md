# Linux #5144 reported J616c GPU and ANE workload

The contributor reports multi-hour hybrid Vulkan and ANE FSR 4 runs on
J616c (M4 Max, T6041, H16 ANE) with no reported output mismatches or
hangs. The reported hybrid processing time was 2.636 ms at 1080p and
6.389 ms at 3456×2234. The description gives the platform and workload.
It does not identify the exact tested kernel revision or binary digest.

This is the contributor's workload observation. The pending fence
handling findings concern submission and device teardown separately.

[Contributor hardware report](https://github.com/aurora-silicon/linux/pull/5144)

[Review findings](https://github.com/aurora-silicon/linux/pull/5144#issuecomment-7515669940)
