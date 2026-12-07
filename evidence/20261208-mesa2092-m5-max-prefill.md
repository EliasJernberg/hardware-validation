# Mesa #2092 M5 Max prefill A/B

The contributor reported an interleaved A/B against `27bc0de` on an M5 Max with fans at maximum, using 4,096-token prompts with draft depth zero. The benchmarked driver revision and board code were unreported. [Contributor results](https://github.com/aurora-silicon/mesa/pull/2092)

| Model | Baseline tokens/s | Candidate tokens/s |
| --- | --- | --- |
| Qwen3.5-4B | 4,377.5 / 4,379.0 | 4,494.5 / 4,504.2 |
| Qwen3.8-Flash-Next | 2,610.7 / 2,613.2 | 2,617.0 / 2,613.6 |
| Qwen4-35B-A3B | 5,104.4 | 5,093.8 |

The contributor reported that the final build produced identical `glm53_gemm_q4_k_bx` ISA to the benchmarked driver and identical `gemm_bf16_nt_nax` ISA to the baseline. This comparison covers the named shaders. An exact-revision M5 Max benchmark remains unreported.
