# Linux #5029 on the J700 without Touch ID

The contributor tested exact head `91b5ffb8b1536780753d808cbadbcdf642ada6bd` on a base J700 MacBook Neo (T8140) with `7.3.0-j700-main+`, boot ID `88c989a8-b6c1-44fa-94b7-8f32c5138694`. The device tree marked the fingerprint sensor disabled, `/dev/sep-bio` stayed absent, and the remaining SEP services came up in 1,451 ms with zero `apple_sep` errors. The userspace readiness service succeeded.

All 21 in-kernel SEP KUnit cases passed. After a five-second s2idle cycle, the biometric node was still absent, the keystore, keybag, and hardware RNG remained available, and the kernel reported zero SEP errors. The machine returned to stock `7.3.0-41.fc44.aurora.aarch64` with zero failed units.

This row covers the J700 configuration without a fingerprint sensor. The contributor's run did not exercise the Touch ID-equipped configuration.

[Contributor’s exact-head hardware result](https://github.com/aurora-silicon/linux/pull/5029#issuecomment-7488855560)
