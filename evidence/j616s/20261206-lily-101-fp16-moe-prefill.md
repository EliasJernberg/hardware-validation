# Lily #101 FP16 MoE prefill on J616s M4 Pro

The contributor reports native Borealis tests on J616s (M4 Pro T6040) at Lily revision `22922140e05255a545162d33fe57519a7061fb6d`. Five grouped MoE GEMM tests, one FP16 GEMM and MoE fallback test, and ten metal-interface tests passed. The reported cancellation tests cover Q4_K and Q5_K at K=512 with expected -0.0625 and a separate exact zero-weight case. The reported 512p/32d and 2048p/32d greedy digests match main `9f3e67a`. Three interleaved pairs gave reported median prefill changes of +3.40% and +2.67% for those workloads. The author also reported 30 shader validations.

This row records the tested pre-merge revision. The PR subsequently moved to `f8c029b83fc7d0ae017eadb2a1fdf16cb4899cc5` and that revision still needs native evidence. The report gives no kernel pin.

[Contributor test report](https://github.com/aurora-silicon/aurora-lily/pull/101#issuecomment-7451400527)

[PR benchmarks and test summary](https://github.com/aurora-silicon/aurora-lily/pull/101)
