# aurora-silicon/speakerguardd#373 exact-head 2-family verification

- **PR:** https://github.com/aurora-silicon/speakerguardd/pull/373
- **Exact head:** `650d25fcdf2e2c9ccae91b1f0c491da3d5a1c6c0`
- **Date:** 2026-12-08T18:00Z (2026-12-09 05:00 AEDT)
- **Scope:** `packaging/session/speakerguardd-session`, `packaging/session/test_session.py` (100% silent native `aarch64` verification, zero playback, zero deployment, zero reboot)
- **Result:** **PASS** (2 SoC families)
  - `K114s` (`apple,k114s,apple,t6050`, M5 Pro, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, Python `3.14.10`): `py_compile` OK; `python3 -m unittest test_session.py -v` **88/88 OK** (`0.109s`).
  - `J700` (`apple,j700,apple,t8140`, MacBook Neo A18 Pro, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, Python `3.15.2`): `py_compile` OK; `python3 -m unittest test_session.py -v` **88/88 OK** (`0.129s`).
- **Tainted:** no
