# Linux #5124 J413 and J615 microphone admission

MIC-HQ-AIRS ran guarded one-shot trials using matching DTBs and the default
kernel command line. Times are milliseconds after the indicator request.
Each probe discarded its 256-frame read.

| Mac | Exact kernel source | Array present → first read | Low-power present → first read | Fresh array present before first post-resume read |
| --- | --- | --- | --- | --- |
| J413 | `f7516e660abd68baaf576d7bad6f107b53bc2495` | 17.966 → 33.890 | 16.112 → 58.182 | 13.7 ms |
| J615 | `fbdb32eefb0f7ca5269ba8ad697d525d1b16d791` | 3.939 → 19.372 | — | 13.4 ms |
| J615 | `f7516e660abd68baaf576d7bad6f107b53bc2495` | 9.902 → 25.395 | 11.305 → 55.361 | 13.5 ms |

With the panel off, all tested paths returned `EPERM` before presentation
or read. The older J615 DTB only wired the array indicator. The J615
`f7516e66` trial was held for viewing with the saved default preserved.

On the J413 branch under test, MTP probe failed and ANE was missing. Both
worked on the saved baseline. During the separate J615 viewing check,
the `f7516e66` kit drew a bar below the visible notch. These admission
timings do not establish the outline shape or apply to later heads.

[J413 and earlier J615 hardware receipt](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7511608848)

[J615 exact-head low-power follow-up](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7511841834)
