# Aurora Lily #89 Qwen GGUF grouped MoE on J616s

The author reports 15/15 selected tests on J616s (M4 Pro, T6040, Borealis) at `4131124a977279c9b9bd49f42bf366556f8fcd6b`. The reported coverage includes skipped experts, partial columns, the finite Q8_0 accumulator case and the eight quant types in the grouped fixture. The kernel build ID was unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89).

Three paired `Qwen4-35B-A3B-UD-IQ4_NL` runs with 512 prefill tokens, 64 decode tokens and drafting disabled reported median prefill of 484.1 tokens/s on dense parent `7af67551` and 622.3 tokens/s at this revision. Median decode was 51.7 and 51.6 tokens/s respectively. The separate tiny-BF16 regression identified during code review has no native result. [Benchmark and test details](https://github.com/aurora-silicon/aurora-lily/pull/89).
