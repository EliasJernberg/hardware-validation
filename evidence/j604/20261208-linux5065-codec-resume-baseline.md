# J604 headphone codec resume baseline

The Linux #5065 contributor reports a post-sleep headphone-jack and DC impedance-detection failure on J604 running `linux-aurora 1.1715`. The live baseline showed that codec state after wake differed from a fresh boot.

The proposed fix at `686dcec437b3167a73e00861f753ecb65d569eda` has an author-reported 62/62 QEMU ARM64 KUnit result. The J604 report records the baseline failure. Live s2idle and deep-sleep qualification of the replacement remains pending.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5065)

## Native validation of the fix

The contributor later booted J604 on `7.3.0-1-1.1716-ARCH`, reporting that it carries the exact `686dcec437b3` change. Three consecutive deep-sleep cycles completed. Post-wake jack detection returned to the clean idle state, awake plug/unplug switched correctly, and a headphone plug during sleep was detected immediately after wake. The contributor reported no hangs and zero CS42L84 errors across the three cycles.

[Native follow-up](https://github.com/aurora-silicon/linux/pull/5065#issuecomment-7495244993)
