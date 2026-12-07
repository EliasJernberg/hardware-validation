# aurora-silicon/omarchy-aurora#33 (`c9f4be44`) — 2-Family Exact-Head Verification

- **PR**: `aurora-silicon/omarchy-aurora#33` (`vm-test: publish aurora,efi-system-partition alongside legacy alias`)
- **Tested head**: `c9f4be44` (archive sha256 `4a1a521468eb294b83d5466270b1445464164eb519b699feaac4aa026f99c4f2`)
- **Date**: 2026-12-08 (`2026-12-07T19:08Z`)
- **Result**: **PASS**
  - `J700` (MacBook Neo, `T8140`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): `py_compile` OK, `test_vm_contract.py` **8/8 PASS** (including `test_vm_publishes_aurora_chosen_esp_with_legacy_alias`); live `/proc/device-tree/chosen/{aurora,asahi},efi-system-partition` both present (37 bytes); `SELinux=Enforcing`, `FAILED_UNITS=0`.
  - `J713` (MacBook Air 13" M4, `T8132`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): `py_compile` OK, `test_vm_contract.py` **8/8 PASS**; live `/proc/device-tree/chosen/{aurora,asahi},efi-system-partition` both present (37 bytes); `SELinux=Enforcing`, `FAILED_UNITS=0`.
