# Linux #5070 J700 native DCP selftests

GX-ROWS ran source tests from Linux `39b5a58da2f3f86249e83aff86a01191096763c9` on J700 with the saved kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge` and Clang 23.1.5. All six modified Asahi host-test scripts passed. The Apple DCP selftest passed all 107 selected cases, including the changed lifecycle, refresh-rate and transaction cases. The sparse source archive lacked the top-level build files needed by the USB Kconfig case. [GX-ROWS native results](https://github.com/aurora-silicon/linux/pull/5070#issuecomment-7495158137)

There was no reboot and the host stayed enforcing with zero failed units. The separate [J613 display run](../j613/20261208-linux5070-39b5a58d-clamshell-displays.md) covers the live clamshell path on the candidate kernel.
