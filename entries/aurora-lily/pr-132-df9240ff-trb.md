# aurora-silicon/aurora-lily#132 (`df9240ffea659af64a2ca5dba22e0b2eb05914bb`) — 3-Mac / 3-Family Exact-Head Verification

- **PR**: `aurora-silicon/aurora-lily#132` (`inkling2: add BQ=8 8x8x8 Split-K attention and readonly NVFP4/mix loads`)
- **Tested head**: `df9240ffea659af64a2ca5dba22e0b2eb05914bb` (binary sha256 `c08010be313a1ee40e08a4f5ad3c71de72683cd5c15d300105bb7ccfb22b65fd`)
- **Date**: 2026-12-08 (`2026-12-07T20:13Z`)
- **Result**: **PASS — 32/32 `kernels::inkling2` PASS (0 failed) on all 3 SoC families**

| Mac | SoC / GPU | Kernel | `kernels::inkling2` | Duration | Health |
| --- | --- | --- | --- | --- | --- |
| `J700` (MacBook Neo) | `T8140` / `G17P B1` | `7.3.0-84734bd09c79-47817180667.1-aurora-edge` | **32/32 PASS** (incl. `attention_m8_bq8_split_rel_matches_cpu_single_and_multi_tile`) | 19.84s | `Enforcing`, `0` failed, `DMESG_FAULT_DELTA=0` |
| `J713` (M4 Air 13") | `T8132` / `G16G B0` | `7.3.0-84734bd09c79-47817180667.1-aurora-edge` | **32/32 PASS** | 8.33s | `Enforcing`, `0` failed, `DMESG_FAULT_DELTA=0` |
| `K114s` (M5 Pro 14") | `T6050` / `G17S B1` | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | **32/32 PASS** | 4.79s | `Enforcing`, `0` failed, `DMESG_FAULT_DELTA=0` |
