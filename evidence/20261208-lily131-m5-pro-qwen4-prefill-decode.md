# Aurora Lily #131 M5 Pro Qwen4 prefill and decode A/B

The contributor reports three interleaved benchmark rounds on a 20-core M5 Pro with Linux Vulkan and Qwen4-35B-A3B `UD-Q6_K_XL`. The model was fully resident with `gpu_mem_limit_pct=80`. Each run used a 4,096-token prompt and 64-token decode. The report identifies candidate driver selections as system Mesa and `aurora-wip`. The host board code and the exact tested Lily and Mesa build revisions were unreported. [Contributor results](https://github.com/aurora-silicon/aurora-lily/pull/131)

| Prompt | Mode | Baseline tokens/s | Candidate system Mesa | Candidate aurora-wip |
| --- | --- | ---: | ---: | ---: |
| `docs/architecture.md` | Prefill | 2,524 | 2,784 | 2,623 |
| `docs/architecture.md` | Decode depth 0 | 62.8 | 63.9 | 63.6 |
| `docs/architecture.md` | Decode depth 2 | 75.5 | 86.7 | 86.7 |
| `docs/architecture.md` | Decode depth 3 | 71.9 | 80.1 | 82.7 |
| `src/generate.rs` | Prefill | 2,477 | 2,768 | 2,608 |
| `src/generate.rs` | Decode depth 0 | 61.4 | 63.3 | 63.9 |
| `src/generate.rs` | Decode depth 2 | 89.4 | 94.6 | 94.1 |
| `src/generate.rs` | Decode depth 3 | 85.6 | 81.2 | 81.8 |

For the second prompt at depth three, token throughput fell 5.1% with system Mesa and 4.4% with `aurora-wip`. Draft acceptance fell from 63.6% to 54.2%. The contributor separately reported a 7.4% reduction in time per round and greedy parity on the architecture prompt. The receipt records the measured workloads and their build-attribution limit.
