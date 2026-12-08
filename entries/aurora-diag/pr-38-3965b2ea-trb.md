# aurora-silicon/aurora-diag#38 — K114s (M5 Pro / T6050) Native aarch64 Verification

- **PR**: https://github.com/aurora-silicon/aurora-diag/pull/38
- **Exact head**: `3965b2eaaee49c697a4ac90887aa8e5c98f39b29`
- **Source archive SHA-256**: `916541960e23b2d2f723ad4ee9c1cd6c500cc467238537213ed34e37ce76bb07`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machine**: `K114s` (MacBook Pro 14-inch M5 Pro, `apple,k114s,apple,t6050`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=08e273e2-51a8-4c61-a0f3-a82d021c310d`, zero reboot)
- **Result**: **PASS** (zero speaker playback)
  - `py_compile`: `OK` (`micstandard.py`, `test_mic_standard.py`)
  - `tests/test_mic_standard.py`: `Ran 10 tests in 0.004s — OK`
  - Full unittest suite (non-root): `Ran 232 tests in 14.567s — OK (skipped=2)`
  - Read-only `aurora-diag --json mic-standard` (no `--gate`): `rc=1` on pre-standard saved kernel
  - `dmesg` delta: `0`
- **Local trace**: `/Volumes/AuroraS500/traces/audio/20261208-test-rows-b-diag38/`
