# APFS #90 read-only system firmware planner on J700

UPGRADE-FLOW ran aurora-stub built at 39c7dda4adc18b1bb5b6e0db3d7a1a0b8f6d10de on a J700 MacBook Neo (T8140) with EDGE f5f6446c. Both iSCPreboot and the running system reported 26.6.2, and the target was 27.2.

The read-only `macos-update` plan reported BELOW and printed six steps. The `stub-finish` plan printed its refusal. This test exercised planner output only. The firmware update and startup-disk selection were outside the test. The machine was released with Aurora still selected as its startup disk and no one-shot boot pending.

[Changes and exact-head test report](https://github.com/aurora-silicon/apfs/pull/90)
