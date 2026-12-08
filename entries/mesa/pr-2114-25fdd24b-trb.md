# aurora-silicon/mesa#2114 — 3-Family AGX2 (J700 + K114s + J616s) Borealis Verification

- **PR**: https://github.com/aurora-silicon/mesa/pull/2114
- **Exact head**: `25fdd24bf0399224633d37018706757162f66183`
- **Overlay**: F45 arm64 run `48046331815`, tarball sha256 `24fc8e4860d6`, `libvulkan_asahi.so` sha256 `bf8234147cc2`, `Mesa 26.3.0-devel (git-25fdd24bf0), Borealis, derived from Honeykrisp`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machines (zero reboot)**:
  - `J700` (`apple,t8140` / `G17P B1`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `boot_id=a6f9fa26`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
  - `K114s` (`apple,t6050` / `G17S`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=08e273e2`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
  - `J616s` (`apple,t6040` / `G16S`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `boot_id=e7936f96`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
- **Local trace**: `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2114/`
