# aurora-silicon/aurora-platform#31 (`9cd3d543`) — 2-Family Exact-Head Native ARM64 Verification

- **PR**: `aurora-silicon/aurora-platform#31` (`usb-gadget: network, serial port and disk for a USB host`)
- **Tested head**: `9cd3d543` (archive sha256 `d36c13eb5411e41226a194b97159eb6b08a4a9d75deed87cfa0b0dab761c252d`)
- **Date**: 2026-12-08 (`2026-12-07T20:23Z`)
- **Result**: **PASS (44/44 non-shellcheck `test_usb_gadget.py` PASS on both `J700` and `J616s`)**
  - `J700` (MacBook Neo, `T8140`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): `test_usb_gadget.py` **44/44 PASS** (`Ran 45 tests, OK (skipped=1)`), `SELinux=Enforcing`, `FAILED_UNITS=0`.
  - `J616s` (M4 Pro 16", `T6040`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): `test_usb_gadget.py` **44/44 PASS** (`Ran 45 tests, OK (skipped=1)`), live UDC `392280000.usb` present, `SELinux=Enforcing`, `FAILED_UNITS=0`.
