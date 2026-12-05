# Lily #96 causal prefill attention on J616s

At exact Lily head `b9f1b5ad864ff5e31de4794a8822148a039af555`, the contributor reported 23/23 applicable attention tests and 10/10 backend tests on the J616s M4 Pro with Borealis. The real-text 512-token prompt plus 32 decode tokens matched byte-for-byte. A synthetic 4096-token prompt plus four decode tokens also had the same token digest. Interleaved A/B runs reported prefill gains of 0.31%, 2.21% and 1.14% at prompt lengths 512, 2048 and 4096 respectively.

This evidence covers the reported J616s configuration and workload. The separate reviewer replay identified limits and BF16 range cases outside these measurements.

[Contributor result](https://github.com/aurora-silicon/aurora-lily/pull/96) · [Exact-head review](https://github.com/aurora-silicon/aurora-lily/pull/96#pullrequestreview-6206908194)
