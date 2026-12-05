# Lily #95 small cooperative-matrix SGEMM on J616s

The PR reports exact Lily `af31380cb483278752033a68645887f7087db3c1`
on J616s (M4 Pro, T6040) with Borealis Vulkan. Four named SGEMM regression
tests passed, including odd-K tails, partial columns, BF16 and F32 outputs,
and overflow fallback. Ten backend tests passed and all 32 real-text
greedy tokens matched.

A same-machine comparison against `d8eb728` reported Q8_0 shader time
at 512 tokens falling from 17.219 to 13.762 ms and BF16 shader time falling
from 2.961 to 2.095 ms. Median prefill throughput at 512 tokens increased
from 614.05 to 620.3 tokens/s for the reported Qwen4-35B-A3B configuration.

[Exact-head hardware tests and benchmark report](https://github.com/aurora-silicon/aurora-lily/pull/95).
