# Mesa #2155 J700 YCbCr formats and image arrays

The bare-metal J700 MacBook Neo ran Mesa `688af4c6435733148a271a5598cfd3b3920c35f7` on Linux `7.3.0+`. The operator verified the mapped Vulkan library and both advertised 2-plane 4:4:4 and image-array extensions. Tainted evidence: no. [J700 exact-head result](https://github.com/aurora-silicon/mesa/pull/2155)

The Vulkan CTS reported 3,563 passes and 1,731 unsupported cases from 5,294 selected tests, with zero failures, crashes or GPU kernel errors. All four 2-plane 4:4:4 bit depths were covered. The multi-plane array format cases across six shader stages passed 288/288. The PR records a second-family exact-head row as outstanding.
