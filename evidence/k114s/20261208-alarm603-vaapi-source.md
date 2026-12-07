# ALARM #603 VA-API package source checks on K114s

K114s (T6050) ran the native AArch64 source checks for ALARM PR head `1a2fb3fb8711342e9510de9274e04a791575d081`. The running kernel was `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.

The PKGBUILD passed Bash syntax checking and retained `aurora_drv_video.so` after removing the legacy `asahi_drv_video.so` alias. All 76 scoped repository tests passed. This receipt covers recipe inspection and native unit tests. Installed VA-API driver discovery and video decode remain outside this run's scope.

[Contributor's K114s and J413 receipt](https://github.com/aurora-silicon/alarm-aurora/pull/603#issuecomment-7491894053)
