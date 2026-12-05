# Aurora Lily #89 Qwen GGUF grouped MoE on J616s

The author reports 15/15 selected tests on J616s (M4 Pro, T6040, Borealis) at `4131124a977279c9b9bd49f42bf366556f8fcd6b`. The reported coverage includes skipped experts, partial columns, the finite Q8_0 accumulator case and the eight quant types in the grouped fixture. The kernel build ID was unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89).

Three paired `Qwen4-35B-A3B-UD-IQ4_NL` runs with 512 prefill tokens, 64 decode tokens and drafting disabled reported median prefill of 484.1 tokens/s on dense parent `7af67551` and 622.3 tokens/s at this revision. Median decode was 51.7 and 51.6 tokens/s respectively. The separate tiny-BF16 regression identified during code review has no native result. [Benchmark and test details](https://github.com/aurora-silicon/aurora-lily/pull/89).

## Replacement head 1d893dce

The author ran exact `1d893dcef21fcd0f8758b2ae5234a072513efe4a` on J616s (M4 Pro T6040, Borealis). All 13 selected Rust tests and all 15 grouped SPIR-V validations passed. The native cases cover isolated BF16 input and weight underflow, Q8_0 underflow and product overflow, and zeroing the skipped-expert path from a nonzero sentinel. The report leaves the kernel build ID unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89#issuecomment-7444569148).

Three paired ABBA runs of Qwen4-35B-A3B-UD-IQ4_NL at 512 prefill tokens, 64 decode tokens and no drafts measured median prefill 616.1 tokens/s (613.8–619.2) versus 581.2 (579.0–581.9) on the #86 base `8f2b0126`. Decode was 56.95 versus 57.15 tokens/s. The separate host arithmetic check for cancellation between flagged and unflagged steps has no native result in this receipt.

## Replacement head 2582076c

The exact J616s retest at `2582076c5a1770aa8da00f4c4c62dd8c241492f8` passed 13 selected Rust tests and 15 grouped shader validations. Three paired 512-prefill/64-decode runs reported median prefill 604.0 tokens/s (600.6–605.4) versus 580.6 (579.3–583.6) on dense base `8f2b0126`. Decode was 56.8 versus 56.9 tokens/s. The receipt leaves the kernel build ID unspecified. The added mixed-cancellation fixture satisfies the shader's full-K fallback, leaving the new in-order shared-memory path to a separate test. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89#issuecomment-7444774087).

## Replacement head 3b64b34d

The author reports 13/13 selected Rust tests and 15/15 grouped SPIR-V validations on J616s (M4 Pro T6040, Borealis) at exact `3b64b34d837b9296d017fe2fcbc3dda850a988ae`. The corrected mixed-cancellation fixture keeps the post-loop product bound at 32,768, so it exercises in-order subgroup scratch replay. The retest also covers isolated BF16 activation and weight underflow, Q8_0 underflow and overflow, and skipped-expert zeroing. The report leaves the kernel build ID unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/89#issuecomment-7444924503).

Three paired 512-prefill/64-decode trials on Qwen4-35B-A3B-UD-IQ4_NL with drafting disabled measured 605.0 prefill tokens/s (602.8–608.2) versus 582.4 (581.3–583.5) on #86 base `8f2b0126`. Median decode was 56.55 versus 56.75 tokens/s.

## Forward-merged head f1ab26b7

The author reports 15/15 Qwen grouped MoE, `sgemm_part_m8` and Vulkan backend tests on J616s at `f1ab26b7a0f8b56a098af918c33a30d53f29fc90` after merging base `04a9c538`. The benchmark figures above are from `3b64b34d`. [Exact forward-merge retest](https://github.com/aurora-silicon/aurora-lily/pull/89#issuecomment-7445368501).
