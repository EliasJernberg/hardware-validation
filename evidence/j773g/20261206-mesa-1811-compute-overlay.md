# Mesa #1811 compute overlay on J773g

On a stock J773g boot, the contributor verified the loader used the exact `5fd624a7cf283476314538aa2576c11c7f2fa6c4` Borealis arm64 overlay. The compute-opt unit suite passed. Affine unswitch, IV divmod and byte stencil each matched all 4,096 CPU and stock output elements. All four Vulkan benchmark probes validated, with 11,386 GPU jobs and zero reported recoveries or hangs. Stock Borealis was verified after cleanup.

[Exact hardware result](https://github.com/aurora-silicon/mesa/pull/1811#issuecomment-7450099321)
