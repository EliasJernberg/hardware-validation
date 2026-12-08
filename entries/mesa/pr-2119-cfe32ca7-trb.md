# aurora-silicon/mesa#2119 — AGX2 (K114s G17S + J616s G16S) Borealis Verification

- **PR**: https://github.com/aurora-silicon/mesa/pull/2119
- **Exact head**: `cfe32ca7f2aca7fc347c5e8aba4a0b753af84de6`
- **Overlay**: F45 arm64 run `48050977827`, tarball sha256 `d79625a78f7e`, `libvulkan_asahi.so` sha256 `5e3929720bcc`, `Mesa 26.3.0-devel (git-cfe32ca7f2), Borealis, derived from Honeykrisp`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machines (zero reboot)**:
  - `K114s` (`apple,t6050` / `G17S`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=849c1778`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` `render.mdi` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
  - `J616s` (`apple,t6040` / `G16S`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `boot_id=1288925b`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` `render.mdi` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
- **Local trace**: `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2119/`
  - `J700` (`apple,t8140` / `G17P B1` direct target, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `boot_id=425db672`): **PASS** (`render.light`, `render.mdi` d=1,4 CRC `06f8412a`, `compute.light`, `compute.edge` d=1,4 CRC `27c79e6d`, `15x` `render.mdi` churn, `DMESG_FAULTS_AFTER=0 DELTA=0`)
