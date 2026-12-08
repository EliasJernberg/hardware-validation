# Lily #144 fused controller projection on M4 Pro

The contributor tested `32c519cee9a54ac010dfbae98935c8c94c55aa18` on an
M4 Pro Mac16,7 (G16S, 48 GB), with Mesa 26.3.0-devel Borealis and Linux
`7.3.0-1-56-ARCH`. The new shader passed SPIR-V validation. All 34 Inkling
kernel tests passed, and the 32-token greedy output matched baseline
`560d78c` byte-for-byte.

Three same-machine ABBA rounds with warmed shader caches yielded six samples
per arm. The reported median Inkling 2 Mini prefill throughput rose from
583.50 to 589.30 tok/s at 512 tokens, 668.30 to 675.70 tok/s at 1,024, and
650.90 to 658.40 tok/s at 2,048. The sample ranges were disjoint in all three
cases.

This is the standalone #144 change. A build with both the #143 and #144
fusions active was outside the reported test.

[Contributor native results](https://github.com/aurora-silicon/aurora-lily/pull/144) ·
[Independent source review](https://github.com/aurora-silicon/aurora-lily/pull/144#pullrequestreview-6236396317)
