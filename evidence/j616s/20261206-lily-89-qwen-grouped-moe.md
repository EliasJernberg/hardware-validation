# Aurora Lily #89 Qwen GGUF grouped MoE on J616s

The author reports 15/15 selected tests on J616s (M4 Pro, T6040, Borealis) at `4131124a977279c9b9bd49f42bf366556f8fcd6b`. The reported coverage includes skipped experts, partial columns, the finite Q8_0 accumulator case and the eight quant types in the grouped fixture. The kernel build ID was unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89).

Three paired `Qwen4-35B-A3B-UD-IQ4_NL` runs with 512 prefill tokens, 64 decode tokens and drafting disabled reported median prefill of 484.1 tokens/s on dense parent `7af67551` and 622.3 tokens/s at this revision. Median decode was 51.7 and 51.6 tokens/s respectively. The separate tiny-BF16 regression identified during code review has no native result. [Benchmark and test details](https://github.com/aurora-silicon/aurora-lily/pull/89).

## Replacement head 1d893dce

The author ran exact `1d893dcef21fcd0f8758b2ae5234a072513efe4a` on J616s (M4 Pro T6040, Borealis). All 13 selected Rust tests and all 15 grouped SPIR-V validations passed. The native cases cover isolated BF16 input and weight underflow, Q8_0 underflow and product overflow, and zeroing the skipped-expert path from a nonzero sentinel. The report leaves the kernel build ID unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89#issuecomment-7444569148).

Three paired ABBA runs of Qwen4-35B-A3B-UD-IQ4_NL at 512 prefill tokens, 64 decode tokens and no drafts measured median prefill 616.1 tokens/s (613.8–619.2) versus 581.2 (579.0–581.9) on the #86 base `8f2b0126`. Decode was 56.95 versus 57.15 tokens/s. The separate host arithmetic check for cancellation between flagged and unflagged steps has no native result in this receipt.
