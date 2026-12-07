# J615 ALARM and NixOS Stage 2 source validation

Both source checks ran on J615 (T8122, Fedora 45 aarch64) with kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`, aura Stage 1 `1.0.0b13-g3d517e63`, Stage 2 `dev-13ecd872706b` and U-Boot `2026.07-g5c0d5fe1a222`. The contributor reported zero failed units before and after each run.

- [ALARM #605](https://github.com/aurora-silicon/alarm-aurora/pull/605#issuecomment-7492500591) at `03ddbea04cfe67574b3cce3a06fb48721f43b3b6` passed the PKGBUILD syntax check, 209 updater tests and 42 package-integration tests.
- [NixOS #475](https://github.com/aurora-silicon/nixos-aurora/pull/475#issuecomment-7492527482) at `4212c273e8dd4579ddbcef15925a96fec16b20d8` passed 175/175 Stage 2 updater tests in 2.731 seconds.

The contributor ran both suites read-only from their respective source trees. Installed ALARM and NixOS packages, Stage 2 updates and reboot behavior were outside these runs.
