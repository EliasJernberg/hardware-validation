# Linux #5019 camera indicator stand-in evidence

The contributor attached this evidence to Linux 6a077f8f0a4ba1d17c4beebfbd9924f498947b50. These systems exercise related camera-indicator paths. The affected J704, J813, J815 and K114c systems were outside the runtime tests.

| System | Reported result |
| --- | --- |
| K114s | Shared T6050 ISP and surface 3 path, 90/90 frames. Indicator lit before the first frame and went off after capture stopped. |
| J713 | EDGE 282befd3. Main camera and Desk View each passed 60/60 frames. Indicator lit 263–266 ms before the first frame and went off after capture stopped. |
| J615 and J700 | Both reported 60/60 before and after a 15-second RTC s2idle cycle, with no frame before the indicator lit and the indicator off after capture stopped. |

[Contributor report](https://github.com/aurora-silicon/linux/pull/5019#issuecomment-7483781984)
