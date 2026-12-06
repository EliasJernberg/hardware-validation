# Mesa #1938 attachmentless render bounds on J616s

The contributor ran alternating tests on a J616s M4 Pro with kernel `7.3.0-m4.251`. The PR names head `f8e9c3b125b78cbef331e72a24a7a17849c69b22` and reports that the tested driver build `8e973b38770` differs only by the test files. The tested build was unavailable for an independent source comparison on GitHub.

The test recorded one vertex draw, four vertex draws, and one mesh draw in a 16384 × 16384 × 2048 attachmentless pass with a 64 × 64 viewport and scissor. The two vertex cases passed three repeats on both builds. The mesh case passed three repeats with the change and lost the device on all three repeats at base `dbbc98b3c8b6`. The author reported identical results across 8,345 dEQP-VK cases, including 20 failures on both builds, and 266/266 Asahi Meson tests passed.

The author also reports that a large mesh pass whose shader explicitly writes Layer still exceeded the kernel limits on both builds.

[Contributor test and exact-head source statement](https://github.com/aurora-silicon/mesa/pull/1938)
