# J873g dual JPEG encoder validation

The contributor reports a J873g run with kernel source matching Linux #5060 at `d9cab42dd0624e0fc484791b9a697391eecc44df`. Both JPEG engines probed and encoded 1080p and 4K with NV12, NV16, NV24 and GREY inputs. The concurrent 20-frame test on both engines produced bit-identical output with zero DART or JPEG faults. For 1080p NV12 at quality 90, raw PSNR was 49.73 dB Y, 45.20 dB U and 44.98 dB V.

The contributor also reports 28/28 JPEG KUnit cases, 42/42 DART host tests and clean targeted DT schema validation.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5060)

## Replacement revision

The contributor reports that the four JPEG commits are functionally unchanged after rebasing to `d6cbd134f767a471fafe980251f54ccee8743467` and that the DART and JPEG objects and J873g DTB compiled cleanly. The rebased tree matches the intermediate integration tree `e286053842bd58d7e41a512602ed720bb7b119cd`. The live JPEG results above remain attributed to `d9cab42d`.

[Contributor rebase report](https://github.com/aurora-silicon/linux/pull/5060#issuecomment-7493642899)
