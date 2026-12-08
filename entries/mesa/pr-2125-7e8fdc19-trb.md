# aurora-silicon/mesa#2125 — K114s (M5 Pro / G17S) Borealis Verification

- **PR**: https://github.com/aurora-silicon/mesa/pull/2125
- **Exact head**: `7e8fdc19b1eb05d6fec0c02f17b050281a4f81e0`
- **Overlay**: F45 arm64 run `48057183908`, tarball sha256 `c5af975e248e`, `libvulkan_asahi.so` sha256 `c20070757e5b`, `Mesa 26.3.0-devel (git-7e8fdc19b1), Borealis, derived from Honeykrisp`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machine (zero reboot)**:
  - `K114s` (`apple,t6050` / `G17S`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=849c1778`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
- **Local trace**: `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2125/`
