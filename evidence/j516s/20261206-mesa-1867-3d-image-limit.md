# Mesa #1867 Borealis 3D image limit on J516s

The contributor reports a J516s M3 Pro (G15S B1) and Mesa candidate
`61f7bbe1a7b9153904614b47874ffc2c959c5121`. The kernel and aura builds
are unspecified in the receipt.

- The candidate exposed `maxImageDimension3D = 2048` through
  `vulkaninfo`. The device defaults and library unit suites both passed.
- On the stock build, the contributor observed 2,048 bad slices of
  2,049 for the larger 3D image. Readback from both 2,048-texel
  boundary controls was clean.

[J516s test report](https://github.com/aurora-silicon/mesa/pull/1867#issuecomment-7454368194)
