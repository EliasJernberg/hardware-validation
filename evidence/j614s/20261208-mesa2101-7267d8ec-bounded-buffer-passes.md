# Mesa #2101 J614s native buffer-pass compiler tests

The contributor reported testing source `7267d8ecfa7b83ef1815efe9d2dd86806a5936ee` on J614s (M4 Pro, G17P). The aligned-add and bounded SSBO store test suites failed before the change and passed after it. The assertions-enabled Asahi suite reported 337 passes and three skips. All 1,603 pre-bounds NIR shaders passed compiler validation. [Contributor's exact-source report](https://github.com/aurora-silicon/mesa/pull/2101)

The result covers native compiler tests and NIR validation. Live GPU execution remains a separate test.
