# Mesa #2175 native border swizzle at eb3d462e

GX-ROWS tested exact `eb3d462e239dc74fc56ab292be3da5b14d087e13` with Fedora 45 overlay run `48176579411` (SHA-256 prefix `71874e3c4e1f9be4`). J700 (G17P B1) and J616s (G16S B1) exposed both border-swizzle features. J473 (G14G B0) exposed border swizzle and kept swizzle from image disabled. All six runs across normal and forced-spill modes produced the expected feature values, with the overlay library mapped and no new GPU faults. [Exact native receipt](https://github.com/aurora-silicon/mesa/pull/2175#issuecomment-7533835872)
