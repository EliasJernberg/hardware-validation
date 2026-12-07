# Mesa #2099 on J614s

The contributor reported testing Mesa `e06da3bbdfeb7550c94bc1c697de7677655121f2` on J614s (M4 Pro, G17P). The split texture-coordinate pressure regression failed before the fix and passed after it. The Asahi test suite reported 337 passes and three skips with assertions enabled. The AGX3B shader corpus compiled 781/781 shaders, clearing four preceding failures at the texture operand packing check.

This receipt covers native compiler tests and shader compilation. The contributor did not report rendering those shaders, the running kernel revision, or the Aura version.

[Contributor's exact-head test report](https://github.com/aurora-silicon/mesa/pull/2099)
