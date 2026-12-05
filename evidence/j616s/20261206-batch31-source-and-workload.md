# Batch31 source and workload, 2026-12-06

J616s, J713 and J700 booted `7.3.0-trb-b31` from combined source `1909ee1a1ac5306714b1319423766503a0347537`. All three changed Linux #4588 blobs match `27872d3771f1493b810de62c979721788a1996f0`. The logs show xART guard level 1 and successful restoration of an existing Touch ID identity on J616s and J713. J700 ran with the guard off and restored two existing identities. First enrollment across the read-only initrd-to-rootfs handoff was not part of these runs. [J616s](20261205-test-rows-b-batch31.log), [J713](../j713/20261205-test-rows-b-batch31.log), [J700](../j700/20261205-test-rows-b-batch31.log), [Linux #4588 report](https://github.com/aurora-silicon/linux/pull/4588#issuecomment-7444191046).

All three recorded zero PMGR timeouts and valid compute CRC. J616s and J713 completed two s2idle cycles using `rtc1`. J700 recorded two cycles with `rtc0` and no RTC device-name readback. The PMGR logs establish smoke coverage without an observed timeout. The ATC logs provide ordinary boot and resume coverage without a controlled SuperSpeed retry. The recorded boards do not include J493, whose audio idle-mode behavior changed in Linux #4591. [Linux #4589](https://github.com/aurora-silicon/linux/pull/4589), [Linux #4590](https://github.com/aurora-silicon/linux/pull/4590), [Linux #4591](https://github.com/aurora-silicon/linux/pull/4591).

| PR head | Changed files byte-identical to Batch31 | Scope |
| --- | --- | --- |
| `c165b43fc1d064e79220eb09ea21885aee440964` | 2/2 | Three-board PMGR smoke supplements the separate [J413 deep-sleep ANE test](../j413/20261206-linux-4589-pmgr-ane.md). |
| `84bf8bae4ed1b3db767d3f8a33d83f91a7d1266f` | 2/2 | J713 reported the ordinary USB2 device-role fallback. The controlled SuperSpeed retry and J700 named-PMU wake remain unmeasured in this batch. |
| `a7319581ed9535b800a67fe87cbfddbdf487aa8f` | 5/5 | The 12 changed DTBs listed in the PR are for other models. The three successful boots are fleet regression smoke. |
