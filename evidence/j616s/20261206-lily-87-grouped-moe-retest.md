# Aurora Lily #87 grouped MoE retest on J616s

The author reports 16/16 selected Vulkan tests on J616s (M4 Pro, T6040, Borealis) at `778e24e99e90d620d189ac4af9ffff5936ef7cbf`. The set includes all eight grouped quant types, 32- and 64-row expert tiles, partial output columns and the updated finite Q8_0 replay case. The report does not specify a kernel build ID. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/87#issuecomment-7443964554).

Three paired Inkling-2-Mini-native runs with 512 prefill tokens, 64 decode tokens and no draft tokens reported median prefill of 400.6 tokens/s at this head and 302.2 tokens/s on the dense parent `874af14d`. The author reports byte-identical 64-token greedy output. The separate finite NVFP4 accumulator case identified during review has no native result. [Benchmark results](https://github.com/aurora-silicon/aurora-lily/pull/87), [retest summary](https://github.com/aurora-silicon/aurora-lily/pull/87#issuecomment-7443964554).

## Replacement head e9f1223b

The author ran the revised guard on J616s at exact `e9f1223b404864485ab203a999da0b8caa319300`. All 16 selected tests passed, including the finite-operand Q8_0 and NVFP4 replay tests. All eight grouped shaders passed SPIR-V validation. The same 64-token greedy result matched the baseline byte for byte. The three paired 512-prefill and 64-decode trials measured 384.9 tokens/s prefill (383.8–385.5) versus 302.35 tokens/s (301.7–302.7) for dense base `874af14d`; decode was 33.2 tokens/s on both. The report leaves the kernel build ID unspecified. These results cover the subgroup mapping used by that J616s driver. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/87#issuecomment-7444382905).

## Replacement head d78f3abd

The author reran the suite at exact `d78f3abdbabe31f8cf2561b0792682b619ea821f` on J616s. All 16 selected tests and eight grouped shader validations passed, including the finite Q8_0 and NVFP4 cases. Greedy chat remained byte-identical. Three paired 512-prefill and 64-decode trials reported 387.8 tokens/s prefill (387.1–388.2) versus 302.4 (301.9–303.4) on dense base `874af14d`. Both measured 33.25 decode tokens/s. The kernel build ID remains unspecified. [Exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/87#issuecomment-7444653337).

## Forward-merged head 2f68de3d

The author reports 11/11 selected Inkling MoE and Vulkan backend tests on J616s at `2f68de3d07a92c137d65f7704856cf7e84112c24` after merging base `04a9c538`. The exact-head report covers unit tests and refers to the earlier grouped-MoE benchmarks above. [Exact forward-merge retest](https://github.com/aurora-silicon/aurora-lily/pull/87#issuecomment-7445358219).
