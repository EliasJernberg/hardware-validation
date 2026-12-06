# Linux #4612 J616s P010 qualification

The contributor ran Linux `d5d1d70208f899252e56b70531825a4d35295e4f` on J616s (M4 Pro) with its t6040 J616s DTBs using one-shot boot. The system enumerated ten NV12 sizes and eight P010 sizes. Each P010 size delivered 30/30 frames, 1920x1080 delivered 300/300 in 10.33 seconds, and configuration 6 completed 32/32 starts. Firmware and driver errors and failed units were all zero, with SELinux enforcing. The contributor verified the saved default after the run.

The contributor carried the result forward to landing head `ba7be9cea2b1eb0c34146606d787c4fa994763ea`. The DTBs were reported byte-identical. The source change widens the doubled height comparison to 64 bits. It yields the same result for the reported configuration 6 input heights of 2880 and 5760. The machine ran the earlier revision.

[J616s test receipt](https://github.com/aurora-silicon/linux/pull/4612#issuecomment-7453936441) · [Landing-head comparison](https://github.com/aurora-silicon/linux/pull/4612#issuecomment-7454054679)
