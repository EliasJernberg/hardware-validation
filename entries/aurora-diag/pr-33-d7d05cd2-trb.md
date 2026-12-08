# aurora-silicon/aurora-diag#33 — K114s (M5 Pro / T6050) Native aarch64 Verification

- **PR**: https://github.com/aurora-silicon/aurora-diag/pull/33
- **Exact head**: `d7d05cd2289f32c5e202d1326e39ddb4675ecd40`
- **Source archive SHA-256**: `8619d65e92c5b20f5e9c2fe62575efc474e2ee7120fabc3ea709e35b8f5e48fb`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machine**: `K114s` (MacBook Pro 14-inch M5 Pro, `apple,k114s,apple,t6050`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=08e273e2-51a8-4c61-a0f3-a82d021c310d`, zero reboot)
- **Result**: **PASS** (native unit suite + live negative-control detection on pre-standard saved kernel; zero speaker playback)
  - `py_compile`: `OK` (`cli.py`, `micstandard.py`, `test_mic_standard.py`)
  - `tests/test_mic_standard.py`: `Ran 9 tests in 0.004s — OK`
  - Full unittest suite (non-root): `Ran 226 tests in 14.423s — OK (skipped=2)`
  - Read-only `aurora-diag --json mic-standard` (no `--gate`): `rc=1`, `PASS: one microphone card (AppleK114HPAI)`, `FAIL: card id AppleK114Mic (AppleK114HPAI (a kernel without the standard))`
  - `dmesg` delta: `0`
- **Local trace**: `/Volumes/AuroraS500/traces/audio/20261208-test-rows-b-diag33/`

## 2nd-Family Verification (`J616s` M4 Pro / T6040)
- **Source archive SHA-256**: `d010c093cd80dcc261b0056d250d3356c8cea78b3ce23a98dfa148b372ecb7fb`
- **Machine**: `J616s` (MacBook Pro 16-inch M4 Pro, `apple,j616s,apple,t6040`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `boot_id=c979ec78-64d2-4300-8422-f5f880218c68`, zero reboot)
- **Result**: **PASS** (`py_compile` OK, `tests/test_mic_standard.py` 9/9 OK in 0.008s, full suite 226/226 OK skipped=2 in 23.180s, read-only `mic-standard --json` `rc=1` pre-standard saved kernel, `DMESG_DELTA=0`)
