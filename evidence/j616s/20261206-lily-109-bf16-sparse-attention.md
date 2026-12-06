# J616s Borealis 8x8x8 BF16 sparse attention

The contributor reports J616s (T6040, M4 Pro) on Borealis Vulkan at
[Aurora Lily #109](https://github.com/aurora-silicon/aurora-lily/pull/109)
head `b4564a18c441ddca8ab7e379fde7d45ca206d8e7`, using
Qwen4-35B-A3B UD-IQ4_NL and three interleaved run pairs. The kernel,
Aura and Mesa versions were unspecified.

| Reported workload | Baseline | PR |
| --- | ---: | ---: |
| 4096-token prefill | 793.0 tokens/s | 813.7 tokens/s |
| 8192-token prefill | 776.9 tokens/s | 805.0 tokens/s |
| 4096-token direct Q8 prefill | 793.0 tokens/s | 801.5 tokens/s |

The contributor reports matching greedy digests for both prompt
lengths and direct Q8, 13 passing QSA tests, and near-neutral decode.
Independent compile and validation of both compute shader variants
passed at two optimization levels for Vulkan 1.3. GPU runtime figures
come from the contributor.
