# Mesa #2115 compute barrier coherency on J614s

The contributor reported testing exact
`b00f3f646a1018a487ade3f9d417f398ec2798ab` on a 14-inch MacBook Pro
(M4 Pro, J614s), identifying the Mesa GPU path as G17P / AGX3B. The
assertions-enabled Asahi suite recorded 338 passes, three skips and
zero failures. This included the changed barrier classifier and command
stream tests.

The standalone Vulkan tests used default performance flags and reported
zero mismatches in every listed case. The compute SSBO and UBO chains
used one flush at stream end. The image and indirect-dispatch controls
flushed earlier.

| Case | Barriers | Observed flushes |
| --- | ---: | ---: |
| SSBO write then read | 1,700 | 1 |
| SSBO atomic then read | 1,700 | 1 |
| SSBO write, atomic increment, then read | 2,550 | 1 |
| SSBO write then UBO read | 600 | 1 |
| Image store then texel fetch | 600 | 300 |
| SSBO write then indirect dispatch | 600 | 600 |

The UBO case included both native preamble and dynamic uniform loads.
REVIEW6 separately exercised the ray-query deferred-flush branch in its
host replay.

[Contributor hardware test report](https://github.com/aurora-silicon/mesa/pull/2115)

[Independent review and host replay](https://github.com/aurora-silicon/mesa/pull/2115#pullrequestreview-6239211308)
