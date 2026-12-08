# Mesa #2155 J700 YCbCr formats and image arrays

The bare-metal J700 MacBook Neo ran Mesa `688af4c6435733148a271a5598cfd3b3920c35f7` on Linux `7.3.0+`. The operator verified the mapped Vulkan library and both advertised 2-plane 4:4:4 and image-array extensions. Tainted evidence: no. [J700 exact-head result](https://github.com/aurora-silicon/mesa/pull/2155)

The Vulkan CTS reported 3,563 passes and 1,731 unsupported cases from 5,294 selected tests, with zero failures, crashes or GPU kernel errors. All four 2-plane 4:4:4 bit depths were covered. The multi-plane array format cases across six shader stages passed 288/288.

## AGX3 positive and AGX2 negative controls

GX-ROWS tested overlay `48134837640` at the same Mesa head on saved Linux `669c36d9743b`. J700 advertised both extensions and passed four-layer sampled image creation, YCbCr conversion and array-view creation for all four format bit depths, both normally and with forced spilling. J473's AGX2 GPU kept both extensions and features disabled in both runs. Neither Mac reported new GPU faults. J473 is a negative gate control. Positive M5 execution remains unverified. [Exact two-family receipt](https://github.com/aurora-silicon/mesa/pull/2155#issuecomment-7528446675)
