# aurora-silicon/aurora-diag#34 — K114s (M5 Pro / T6050) Native aarch64 Verification

- **PR**: https://github.com/aurora-silicon/aurora-diag/pull/34
- **Exact head**: `dfef57b663f027c7abc1e8a68e3bddd4c4af25a3`
- **Source archive SHA-256**: `cb973501a2097487cbbcdfdd7031a588e2a447bd41fb3b43b85b13b758711bff`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machine**: `K114s` (MacBook Pro 14-inch M5 Pro, `apple,k114s,apple,t6050`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=08e273e2-51a8-4c61-a0f3-a82d021c310d`, zero reboot)
- **Result**: **PASS** (2nd SoC family alongside `J473` `T8112`)
  - `bash -n packaging/arch/PKGBUILD`: `OK` (`gst-plugins-base: privacy demo camera conversion and ALSA microphone`)
  - `packaging/fedora/aurora-diag.spec`: `Recommends: gstreamer1-plugins-base` verified; `gstreamer1-plugins-base-1.28.9-1.fc44.aarch64` installed and resolvable on `aarch64`
  - Full unittest suite (non-root): `Ran 217 tests in 14.350s — OK (skipped=2)`
  - `dmesg` delta: `0`
- **Local trace**: `/Volumes/AuroraS500/traces/ci/20261208-test-rows-b-diag34/`
