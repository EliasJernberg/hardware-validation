# aurora-silicon/nixos-aurora#476 exact-head 2nd-family verification

- **PR:** https://github.com/aurora-silicon/nixos-aurora/pull/476
- **Exact head:** `16899951f62bda165aaf0ff0c7d6ad3e68642c09`
- **Date:** 2026-12-08T18:16Z (2026-12-09 05:16 AEDT)
- **Target:** `K114s` (`apple,k114s,apple,t6050`, M5 Pro, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, Python `3.14.10`, zero reboot; 2nd SoC family alongside `J473` `T8112` `#issuecomment-7517066456`)
- **Result:** **PASS**
  - `py_compile`: OK
  - `stage2/test_bootchain.py`: **165/165 OK** (`1.727s`)
  - `stage2/test_nixos_stage2.py`: **44/45 OK** (`0.179s`), including all 3 `#476` systemd-boot tests (`test_loader_generation_eligibility_matches_grub_and_systemd_boot`, `test_systemd_boot_configuration_limit_zero_is_unlimited`, `test_systemd_boot_includes_hyphenated_named_profiles`); sole failure is the known pre-existing live `/proc/device-tree` isolation case (`test_main_reports_a_refusal_and_keeps_the_esp`).
- **Tainted:** no
