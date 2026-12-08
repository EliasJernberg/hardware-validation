# libva-v4l2-request-avd (bdb86cb5) distro PRs exact-head 2-family verification

- **Date:** 2026-12-08T18:17Z (2026-12-09 05:17 AEDT)
- **Targets (2 SoC families, zero reboot):**
  - `K114s` (`apple,k114s,apple,t6050`, M5 Pro, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, Python `3.14.10`)
  - `J700` (`apple,j700,apple,t8140`, MacBook Neo A18 Pro, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, Python `3.15.2`)
- **Results (all PASS):**
  - `aurora-silicon/fedora-aurora#701` (`0248231bc50d9d13f910a7badd0675388346e850`): `tests/test_specs.py` **77/77 OK** on both `K114s` (`4.244s`) and `J700` (`4.668s`); `bdb86cb5` pin verified.
  - `aurora-silicon/alarm-aurora#617` (`ac260c98d5d43c20814c7946b80ec7870b0e7f05`): `bash -n PKGBUILD` OK + `tests/test_check_basics.py` **65/65 OK** on both `K114s` (`4.629s`) and `J700` (`6.118s`); `bdb86cb5` pin verified.
  - `aurora-silicon/nixos-aurora#480` (`c4c51c94e08469fa94550ad1411ac53cf66f8480`): `tests/test_libva_pin.py` + `tests/test_check_basics.py` **50/50 OK** on both `K114s` (`2.662s`) and `J700` (`3.543s`); `bdb86cb5` pin verified.
- **Tainted:** no
