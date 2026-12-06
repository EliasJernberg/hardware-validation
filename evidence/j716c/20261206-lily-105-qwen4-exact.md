# Lily #105 Qwen4 kernels and token parity on J716c

The contributor reports J716c (M5 Max, G17X NAX, `ewb-m5`) testing at `661e003c2a81bfdffb3a55d4a6042a333a139c7d` with kernel `7.3.0-daily8+` and AC power. All nine kernel unit tests passed in 0.35 s, including Q8_0, BF16, PLE cancellation, GDN verification and NAX GEMM. The token follow probe matched 17 of 17 tokens with maximum logit difference 3.0e-6. Reported throughput was 172.3 tokens/s at 4K with d=3, 181.3 at 4K with d=5, and 193.6 at 8K with d=5.

[Contributor verification](https://github.com/aurora-silicon/aurora-lily/pull/105#issuecomment-7453886190)
