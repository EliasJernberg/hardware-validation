# Aurora Lily #92 fused BF16 and streaming NVFP4 on J616s

The author reports testing exact `f71483f9bc6efced82fe6c97e4e22cd5609e1388` on J616s (M4 Pro T6040, Borealis). The run passed 38 selected tests and validated 20 SPIR-V modules. Greedy 64-token Inkling-2-Mini-native output matched the control at digest `5c92ff8210fb0ead` with zero and three draft tokens. The report gives no kernel build ID. [Exact J616s report](https://github.com/aurora-silicon/aurora-lily/pull/92).

Three quiet interleaved A/B pairs at 128 prefill and 128 decode tokens, using `1007c43` as the baseline, measured 34.3 versus 33.8 decode tokens/s with drafting disabled and 34.6 versus 34.0 with three drafts. Reported one-token profiling improved from 29.18 to 28.51 ms. [Benchmarks and workload scope](https://github.com/aurora-silicon/aurora-lily/pull/92).
