# aurora-silicon/linux#5125 — K114s (M5 Pro / T6050) Native aurora-sep Verification

- **PR**: https://github.com/aurora-silicon/linux/pull/5125
- **Exact head**: `8eb6e2b25728978ed60934ecaa07327ab0eb15ae`
- **File SHA-256**:
  - `tools/aurora-sep/sensor-present`: `094b8b76e190d65f34414b510b87a4c914a592f29633fd44c47ca46e1c9d87eb`
  - `tools/aurora-sep/aurora-sep-ready.service`: `02cba01e6835624e1f6b4bf1d5b350a7504ce7eb29a02bdd4212ea3cafebb2e1`
  - `tools/aurora-sep/tests/test_sep_sensor_present.py`: `6e84e932e96fc07a84cea029946f61350ffcaae7ee33726fe90a5dc17f069885`
  - `.github/workflows/sep-source.yml`: `49b3a3685d274b67373814e37875448d7cbde3443bdfac72725f33012f1bed45`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machine**: `K114s` (MacBook Pro 14-inch M5 Pro, `apple,k114s,apple,t6050`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=08e273e2-51a8-4c61-a0f3-a82d021c310d`, zero reboot)
- **Result**: **PASS** (2nd SoC family & live positive-control Touch ID sensor host alongside `J473` `T8112` negative control)
  - `py_compile`: `OK`
  - `tools/aurora-sep/tests/test_sep_sensor_present.py`: `Ran 16 tests in 0.009s — OK`
  - Live `tools/aurora-sep/sensor-present` against `/sys/bus/platform/devices/502600000.sep`: `rc=0` (sensor present) in `19 ms`
  - `dmesg` delta: `0`
- **Local trace**: `/Volumes/AuroraS500/traces/touchid/20261208-test-rows-b-linux5125/`
