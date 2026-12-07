# linux#5083 (`6b3e22ba3aa9`) — 2-family native `aarch64` host-test PASS

- **PR:** https://github.com/aurora-silicon/linux/pull/5083
- **Exact head:** `6b3e22ba3aa9fcb3ac9571ef6d78291965bea138`
- **Scope:** Zero-reboot native `aarch64` host/source test execution (`clang 23.1.5`, Fedora 45 `aarch64`) on saved kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`; bare-metal PR-kernel boot + sleep verification is queued in `trb-kbatch51v2` (`47924984556`).
- **Exact file SHA256s:** `pcie-apple.c` `21390a8f9bb7...`, `sleep.c` `196255eed8d4...`, `macsmc.c` `f46ad003e5e6...`, `sleep.h` `81d405eabf7c...`, `pcie-apple-pwren-link-tests.py` `5e9d72c9d49f...`, `t8132-sleep-refuse-tests.c` `24cbc30ab762...`.
- **Results (all PASS, `SELinux=Enforcing`, `failed=0`):**
  - `J616s` (M4 Pro `T6040`, `boot_id=5814e005`): `pcie-apple-pwren-link-tests.py` `11/11 PASS`, `t8132-sleep-refuse-tests.py` `PASS`.
  - `J700` (A18 Pro `T8140`, `boot_id=130434bb`): `pcie-apple-pwren-link-tests.py` `11/11 PASS`, `t8132-sleep-refuse-tests.py` `PASS`.
- **Local traces:** `/Volumes/AuroraS500/traces/kernel/20261208-test-rows-b-linux5083-host/` (`tainted: no`, 0 serials).
