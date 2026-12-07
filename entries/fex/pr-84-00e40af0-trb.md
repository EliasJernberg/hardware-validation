# aurora-silicon/fex#84 (`00e40af0d28f611eadbee6b4970bb37c8bb60150`) — 3-Mac / 3-Family Exact-Head Verification

- **PR**: `aurora-silicon/fex#84` (`Frontend/JIT/IR: inline tiny read-only direct-call leaves, anchor RIP-relative pages, and sink cfinv`)
- **Tested head**: `00e40af0d28f611eadbee6b4970bb37c8bb60150`
- **Binaries (`ENABLE_VIXL_DISASSEMBLER=ON`, `aarch64-redhat-linux-gnu` F45 sysroot)**:
  - `TinyLeafInline`: `6e64d92db9efaa19d44696115409e824c71b1de7883407be7861025dbd03e146`
  - `RIPAnchorAndCfinv`: `10f2c297e5eaf9a5e367e19c97f5f48da69a288c11aadd7a4cdeedeefd1a4d96`
  - `HostFeatures`: `4767e91131c1f2027642bdf711e63cf876dbbf9c8586166de3e4f578a0f81ba8`
- **Date**: 2026-12-08 (`2026-12-07T18:46Z`)
- **Result**: **PASS (150 assertions in 8 Catch2 test cases on all 3 Macs under `PR_AURORA_SET_EXEC_PAGE_SIZE=4096`)**

| Mac | SoC | Kernel | `TinyLeafInline` | `RIPAnchorAndCfinv` | `HostFeatures` | Health |
| --- | --- | --- | --- | --- | --- | --- |
| `K114s` (M5 Pro 14") | `T6050` | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | 115/5 PASS | 21/2 PASS | 14/1 PASS | `Enforcing`, `0` failed units, `DMESG_FAULT_DELTA=0` |
| `J700` (MacBook Neo) | `T8140` | `7.3.0-84734bd09c79-47817180667.1-aurora-edge` | 115/5 PASS | 21/2 PASS | 14/1 PASS | `Enforcing`, `0` failed units, `DMESG_FAULT_DELTA=0` |
| `J713` (M4 Air 13") | `T8132` | `7.3.0-84734bd09c79-47817180667.1-aurora-edge` | 115/5 PASS | 21/2 PASS | 14/1 PASS | `Enforcing`, `0` failed units, `DMESG_FAULT_DELTA=0` |
