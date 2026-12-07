# J604 headphone codec resume baseline

The Linux #5065 contributor reports a post-sleep headphone-jack and DC impedance-detection failure on J604 running `linux-aurora 1.1715`. The live baseline showed that codec state after wake differed from a fresh boot.

The proposed fix at `686dcec437b3167a73e00861f753ecb65d569eda` has an author-reported 62/62 QEMU ARM64 KUnit result. The J604 report records the baseline failure. Live s2idle and deep-sleep qualification of the replacement remains pending.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5065)
