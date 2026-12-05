# Lily #94 token-blocked GDN prefill on J616s

The PR reports exact Lily head
`bf54b874ba24f582cae047f798a8364d231edc3f` on J616s (M4 Pro, T6040)
with Borealis Vulkan. The run passed 16/16 applicable GDN tests and
10/10 backend tests. The GDN tests included CPU and looped-step comparisons,
nonzero initial state, chunk carry, and prefix snapshots. All 32 real-text
greedy tokens matched.

An interleaved comparison with `d8eb72833bcaaebeb4ed03b4ca36debbf0313b09`
on the Qwen4-35B-A3B UD-IQ4_NL workload reported that 512-token GDN shader
time decreased from 29.674 to 23.060 ms. Median end-to-end prefill moved
from 614.6 to 618.6 tokens/s at 512 tokens and from 687.2 to 695.3 tokens/s
at 2,048 tokens. These values apply to the author’s J616s comparison.

[Exact-head hardware test and benchmark report](https://github.com/aurora-silicon/aurora-lily/pull/94).
