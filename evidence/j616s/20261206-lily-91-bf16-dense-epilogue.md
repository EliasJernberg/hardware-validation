# Aurora Lily #91 BF16 dense epilogue on J616s

The author reports 14/14 selected native tests and 6/6 SPIR-V validations for exact `b73110a12a85e351071b1f0d8ed136c6e9e46029` on J616s (M4 Pro T6040, Borealis). The selected tests cover partial output widths, exact Q4_K and Q5_K zero weights, CPU comparisons and the FP32 fallback. The kernel build ID is unspecified. [Exact J616s report](https://github.com/aurora-silicon/aurora-lily/pull/91).

Three paired Qwen4-35B-A3B-UD-IQ4_NL runs (512 prefill tokens, 16 decode tokens, drafting disabled) measured 589.71 prefill tokens/s (588.21–590.44), versus 580.06 (579.78–583.13) on `04a9c538`. Greedy output had matching digest `5c7110c86a55d3c2`. [Benchmark details](https://github.com/aurora-silicon/aurora-lily/pull/91).
