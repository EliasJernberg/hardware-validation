# J516s AVD Interchange capture

The contributor tested J516s (T6030) with the `7.3.0-m3-avd-ix+` kernel
built from Linux `8ea27212accad8fd9540ef3ee5fd88ba41fb1059` with the
T8122 AVD Interchange capability enabled. Stage 2 and DTB identities were
unspecified.

- AX12, 8-bit: 42 frames over four clips (H.264, HEVC and AV1).
- AX03, 10-bit: 51 frames over five clips (HEVC Main 10, VP9 Profile 2
  and AV1).
- All 93 frames had the expected Y and UV data and metadata bounds and
  codec motion-vector tails. Metadata covered 240/240, 920/920 and
  2,040/2,040 active tiles at 640×368, 1280×720 and 1920×1088.
  There were zero padding writes, V4L2 error frames or AVD/DART faults.

The [source comparison](https://github.com/aurora-silicon/linux/compare/8ea27212accad8fd9540ef3ee5fd88ba41fb1059...7323445c8ecc873f13c7e6453ccfaa215c5134ce)
shows the reported capability change as the sole runtime delta in PR
head `7323445c8ecc873f13c7e6453ccfaa215c5134ce`. The run report gives
the trial build identity. [Contributor's test report](https://github.com/aurora-silicon/linux/pull/4761).
