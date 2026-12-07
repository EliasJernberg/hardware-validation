# Linux #5029 matched-DTB SEP smoke with Touch ID

GX-ROWS reported passes on J700 (T8140, Touch ID-equipped) and J615 (T8122) using `7.3.0-aurora-gxb6` at `c8ceb7ca78b22e884840b6968096efd987028da5`. The trial manifest pins Linux #5029 at `91b5ffb8b1536780753d808cbadbcdf642ada6bd`. GX-ROWS reports that the other four PRs in the batch touched separate files and that the files changed by #5029 matched that head byte for byte.

On both machines, `apple_sep` probed cleanly and listed an active `sbio` biometric device. Both passed a 12-second s2idle cycle with zero kernel faults, Oops, or failed units and with SELinux enforcing. Both returned to the saved Edge kernel `f5f6446c` with the trial marker cleared.

This row covers SEP probe, biometric device enumeration, and suspend. A separate J700 run covers the variant without Touch ID.

[GX-ROWS exact-head hardware result](https://github.com/aurora-silicon/linux/pull/5029#issuecomment-7488968965) · [J700 without Touch ID](https://github.com/aurora-silicon/linux/pull/5029#issuecomment-7488855560)
