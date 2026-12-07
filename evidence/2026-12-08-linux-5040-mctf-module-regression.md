# Linux #5040 AVE MCTF module regression on J700 and J615

The contributor tested `apple-ave.ko` built from exact head `8382bdff62d0579488e1b7fc740c88dbaba22db6` on J700 (T8140) and J615 (T8122), both running `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.

| Board | Default denoise PSNR-Y vs clean input | Repeat | H.264 and HEVC encode | DART or AVE faults |
| --- | ---: | --- | --- | ---: |
| J700 | 30.713461 dB | Byte-identical | Pass | 0 |
| J615 | 30.588256 dB | Byte-identical | Pass | 0 |

Both runs used 30 frames at 1080p for the denoise comparison. This receipt covers the module swap and regression checks on the two existing AVE families. The K114s target qualification is recorded separately.

[Contributor’s exact-head module regression](https://github.com/aurora-silicon/linux/pull/5040#issuecomment-7488737814)
