# Lily #101 FP16 MoE prefill recheck on J616s M4 Pro

The PR test summary and Ryan Murray’s review report an exact recheck on the J616s M4 Pro (T6040) with Borealis at Lily `ce3621161ec38eb556d2d9cc08f523eba567d212`. Five grouped-MoE tests, one FP16 GEMM/MoE fallback test and ten metal-interface tests reportedly passed. The reported 512p/32d and 2048p/32d greedy digests match base `9f3e67a`. The report records bit-identical digests in the three-pair comparison. No kernel pin was supplied.

The initial test report for revision `22922140` is in [the previous row](20261206-lily-101-fp16-moe-prefill.md).

[Exact-head review and hardware report](https://github.com/aurora-silicon/aurora-lily/pull/101#pullrequestreview-6208457051)

[PR test and benchmark summary](https://github.com/aurora-silicon/aurora-lily/pull/101)
