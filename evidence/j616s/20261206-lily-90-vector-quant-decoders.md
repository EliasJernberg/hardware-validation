# Aurora Lily #90 vectorized quant decoders on J616s

The author reports 44/44 selected unit tests on J616s (M4 Pro T6040, G16S, Borealis) at exact `31d37718e18126b37b682722dbb8db82bc376963`. Tests span Qwen, GLM, Gemma and the Vulkan backend, including Q4_K/Q5_K exact-zero weights and comparisons with CPU dequantization. The reported kernel build ID is unspecified. [Exact native report](https://github.com/aurora-silicon/aurora-lily/pull/90).

Three interleaved 128-prefill/64-decode pairs on Qwen4-35B-A3B-UD-IQ4_NL reported 58.17 decode tokens/s (58.05–58.33) versus 57.43 (57.31–57.90) on base `04a9c538`, with matching digest `79c2cb5d24c51133`. The short GPU profile reports 0.643 ms for Q5_K MoE-down work versus 0.882 ms on base. [Benchmark and profiles](https://github.com/aurora-silicon/aurora-lily/pull/90).
