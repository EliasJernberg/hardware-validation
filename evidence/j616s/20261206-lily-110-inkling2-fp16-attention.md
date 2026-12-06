# J616s Inkling2 FP16 split-K attention and dynamic verify

The contributor reports J616s (T6040, M4 Pro) on Borealis Vulkan at
[Aurora Lily #110](https://github.com/aurora-silicon/aurora-lily/pull/110)
head `d9caa29e567a6d897e381881572d745122ecf51d`. The workload was
Inkling-2-Mini-native with interleaved three-pair runs. The report
does not specify the Linux, Aura or Mesa versions.

| Reported workload | Baseline | PR |
| --- | ---: | ---: |
| 4096-token verify(4) attention | 5.95 ms | 2.87 ms |
| 2048-token verify(4) attention | 5.13 ms | 2.44 ms |
| 2048-token decode(1) attention | 2.75 ms | 2.42 ms |
| 4096-token benchmark with three draft tokens | 35.4 tokens/s | 37.7 tokens/s |

The contributor reported token-for-token greedy parity and five
passing attention tests. Independent Vulkan 1.3 compilation and
SPIR-V validation passed all five shader variants at two
optimization levels. The runtime timings are contributor results.
