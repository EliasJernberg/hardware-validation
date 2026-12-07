# Fedora #674 Wi-Fi regulatory helper on K114s

K114s (T6050) ran all seven `test_wifi_regdom.py` tests from Fedora PR head `163e9a29ef6c8a39dcc3d7d2d2f445d5397686ac`. The booted kernel was `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. The test run checked the packaged helper, systemd path and service configuration, and udev rule. The live checks read `/etc/localtime` and the global regulatory domain with `iw reg get`.

This run provides native AArch64 source-test and read-only evidence. Installed RPM activation, a live domain change, and recovery after unrelated `/etc` changes remain untested by this run. The existing J473 receipt covers a separate normal-operation runtime test.

- [Contributor's K114s and J713 receipt](https://github.com/aurora-silicon/fedora-aurora/pull/674#issuecomment-7491762120)
- [J473 runtime receipt](../j473/20261208-fedora674-regdom-path.md)
