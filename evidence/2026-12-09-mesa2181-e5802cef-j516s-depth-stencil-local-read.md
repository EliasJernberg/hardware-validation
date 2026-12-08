# Mesa #2181 J516s depth and stencil local read

The author tested exact `e5802cef4bfda000a2ddb167d2cdc3ecd4ad60c0` on J516s (T6030, G15S B1) against aurora-wip `6312555ac0b6`. All 24 depth and stencil local-read cases and all 170 local-read cases passed. The base passed 146 of the 170 cases and marked the 24 depth and stencil cases unsupported. Both host tests, the Vulkan feature-property test, and all eight smoke cases passed. No GPU faults, hangs, or errors were reported. [PR and native receipt](https://github.com/aurora-silicon/mesa/pull/2181)
