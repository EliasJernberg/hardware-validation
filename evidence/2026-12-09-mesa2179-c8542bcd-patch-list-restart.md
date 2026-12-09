# Mesa #2179 patch-list restart capability on three GPU generations

The exact `c8542bcd1eb2d068c423326937a7a961a7c84045` Borealis overlay passed six capability checks in normal and forced-spill modes on J700 (G17P), J473 (G14G) and J316s (G13S). Both modes exposed `patchListRestart` on J700 and left it disabled on the two older GPUs. The driver mapping was verified and no new GPU faults were observed. [Native result](https://github.com/aurora-silicon/mesa/pull/2179#issuecomment-7537226778) [Exact overlay build](https://github.com/aurora-silicon/mesa/actions/runs/48202990672)
