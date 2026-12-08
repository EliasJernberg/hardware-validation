# Lily #143 loop-controller prefill on M4 Pro

The contributor tested `aecd7e06898edbc0f98053a818381281f8013efc` on an
M4 Pro Mac16,7 (G16S, 48 GB), using Mesa 26.3.0-devel Borealis and Linux
`7.3.0-1-56-ARCH`. The new BF16 shader passed SPIR-V validation and all 34
Inkling kernel tests passed. Greedy generation of 32 tokens matched the
baseline `560d78c` byte-for-byte.

The contributor ran three same-machine ABBA rounds with warmed shader caches
and six samples per arm. Reported median Inkling 2 Mini prefill throughput
rose from 582.65 to 588.55 tok/s at 512 tokens, 667.95 to 676.25 tok/s at 1,024,
and 650.40 to 658.50 tok/s at 2,048. Each candidate sample was above the
corresponding baseline arm's range.

[Contributor native results](https://github.com/aurora-silicon/aurora-lily/pull/143) ·
[Independent source review](https://github.com/aurora-silicon/aurora-lily/pull/143#pullrequestreview-6236023761)
