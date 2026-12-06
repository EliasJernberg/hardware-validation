# Mesa #1804 prior-head byte-offset probes on J773g

On the superseded head `c090140e66c875e60cf5e0a6526e970629f0ace2`, J773g Vulkan Q4_K, Q6_K and subtraction-guard probes matched CPU, stock and parent output. Compute-chain, deferred-render and convolution benchmarks also validated with zero reported GPU faults or recoveries.

These results describe the earlier head only. The tested inputs did not cover the full-range wrap cases that prompted the replacement proof. The replacement has a separate J614s result.

[Contributor prior-head result](https://github.com/aurora-silicon/mesa/pull/1804#issuecomment-7449354450)
