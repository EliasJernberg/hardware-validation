# J773g W14 combined-kernel regression test

The contributor reports a single J773g boot of `7.3.0-j773g-w14+` based on main `712a9b810880` with five PR revisions applied together. RTC1 s2idle and SoC-off deep sleep both succeeded (2 passes, 0 failures). The reporter saw zero failed units and zero kernel BUG, Oops, WARNING or DART faults. The rows identify the revisions included in the batch and describe regression coverage on T8132.

| Linux PR revision | Observed result |
| --- | --- |
| [#5053 `90487272c6e5`](https://github.com/aurora-silicon/linux/pull/5053#issuecomment-7491574241) | Active USB4 peer, PCIe links and both USB gadget controllers recovered after deep sleep. DP remained connected. |
| [#5051 `a07d60765224`](https://github.com/aurora-silicon/linux/pull/5051#issuecomment-7491574739) | CIO domain, NHI DART and router state restored. Both lanes re-entered CL0. |
| [#5056 `900164bd4e87`](https://github.com/aurora-silicon/linux/pull/5056#issuecomment-7491575273) | ANE probed and remained available after both sleep modes. |
| [#5029 `75165152ca2c`](https://github.com/aurora-silicon/linux/pull/5029#issuecomment-7491575779) | SEP initialized 12 endpoints, opened the key store, registered hwrng and returned from deep sleep. |
| [#5054 `e54be2975509`](https://github.com/aurora-silicon/linux/pull/5054#issuecomment-7491576208) | PMP thermal active at boot, with successful RTKit reinitialization after deep sleep. |
