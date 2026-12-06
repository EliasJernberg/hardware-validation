# Lily #99 narrow decode GEMV on J616s M4 Pro

The Core report records an ABBA comparison and a bit-exact digest check on J616s M4 Pro with Borealis at Lily head `715e14d175a057bfc3851ff55eb9da4bef638d87`. It separately reports 16 shader validations and zero workgroup-memory bytes. The PR reports three interleaved comparisons against 06ed2e2 on Qwen4-35B-A3B-UD-IQ4_NL. Decode throughput was 58.3 to 59.3 tok/s at 128p/64d, 57.8 to 58.8 tok/s at 512p/64d, and 57.3 to 58.3 tok/s for a real-text 512p/32d run. The reported 128p/64d digest was `1e8b76e7cfae16b0` and the real-text digest was `87b6459b39f336c8` with 32/32 matching greedy tokens. No kernel pin is reported.

[Exact-head hardware report](https://github.com/aurora-silicon/aurora-lily/pull/99#issuecomment-7449565233)

[Benchmark details and test report](https://github.com/aurora-silicon/aurora-lily/pull/99)

## Recheck after merging main

Lily head `a1ac89994a5f2fb32adeb6231811121b0cfa68c5` merged main and preserved both tests from the append conflict. On J616s M4 Pro (T6040) with Borealis, the author reports eight Vulkan 1.3 shader validations, 2/2 narrow GEMV checks, 3/3 general GEMV tests, the stable grouping boundary test and 10/10 metal-interface tests. The updated PR reports Qwen4-35B-A3B 512p/32d decode parity and a quiet three-pair ABBA pass on this head. The earlier timing and digest values above refer to the original head. No kernel pin is reported for the recheck.

[Exact replacement test report](https://github.com/aurora-silicon/aurora-lily/pull/99#issuecomment-7449816406)
