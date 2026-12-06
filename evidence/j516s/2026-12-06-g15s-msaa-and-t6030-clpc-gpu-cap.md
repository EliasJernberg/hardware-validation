# J516s (Mac15,7 / T6030 / G15S) — G15S 2x MSAA Reload Exemption & T6030 CLPC Low-Power GPU Cap

Date: 2026-12-06
Machine: MacBook Pro 16-inch M3 Pro (`J516s`, `Mac15,7`, `T6030`, `Apple M3 Pro (G15S B1)`, `0x6030`)

## 1. Mesa #1906 — `asahi: exempt G15S 2x MSAA reload from uncovered-tile spill` (MERGED)

- PR: https://github.com/aurora-silicon/mesa/pull/1906
- Exact commit: `ecf40fe726b6a21b5695ce4e8d2e00895b27c6b6` (base `9ae35590fc09`, merged into `aurora-wip`)
- Artifact: `libvulkan_asahi.so` sha256 `c3c6735d8e2d2a472bd56c7a38bdb996e67dc51e58c4b8f20c7f058760e6ba18`
- Kernel / boot: stock `7.3.0-f3822` + Aura `1.0.0b17-g683a128b` (`boot_id=867e15d6-42a0-4694-9e0b-fc2296d0880e`)
- Unit tests: `asahi-agx-chip` 919/919 PASS, `asahi-agx-chip-caps` 542/542 PASS, `hk_pass_merge_test` 955/955 PASS, `meson test --suite asahi` 451/453 OK (only 2 pre-existing unrelated `g17s` `swtnl-xfb` failures).
- Live Vulkan wide-sample 2x/4x MSAA reload + 3x merged-pass suite (`64x64`..`3456x2234`, `1`..`16` layers, empty reload, corner-draw on tile `(0,0)`, 3x merged empty/mixed reload):
  - 16-byte (`RGBA32_{UINT,SINT,SFLOAT}`): 280/280 PASS (180/180 2x + 100/100 4x), 0 FAIL
  - 12-byte (`RGB32_{UINT,SINT,SFLOAT}`): 280/280 PASS (180/180 2x + 100/100 4x), 0 FAIL
  - Total: 560/560 PASS, 0 FAIL, 0 GPU faults
- Live Vulkan CTS: `dEQP-VK.multiview.multisample.*` 8/8 PASS; `dEQP-VK.pipeline.monolithic.multisample.{3d,alpha_to_coverage*,min_sample_shading,sample_mask}` 60/60 supported PASS, 0 FAIL, 0 GPU faults.

## 2. Linux #4792 — `arm64: dts: apple: t6030: enable CLPC low-power GPU cap`

- PR: https://github.com/aurora-silicon/linux/pull/4792
- Exact commit: `c651c98f94a8d1a0ec1273afd8862c6a82879e68` (base `f344c9b1e758`)
- Kernel / boot: `7.3.0-m3-clpcgpu+`, `boot_id=c0913ad1-b43f-4a1d-8e74-75d7a763ba8a`, Aura `1.0.0b20` stage2 (`814eeaf1c193cf4819bf218d8f4f8b39559b8b13ddccc8e86ce362ca95a60d4d`)
- Host test: `python3 tools/asahi/clpc-gpu-get-tests.py` PASS; `t6030-j516s.dtb` and `t6030-j514s.dtb` built with 0 warnings.
- Live DT & driver binding:
  - `/proc/device-tree/performance-controller`: `apple,low-power-frequency-max-mhz=2808`, `apple,low-power-mw=30000`, `apple,low-power-gpu-cap`, `apple,low-power-smc-notice`
  - `/proc/device-tree/soc/gpu@292400000/apple,clpc` bound with devlink `consumer:platform:292400000.gpu`
  - `/sys/class/platform-profile/platform-profile-0` (`apple-clpc`): `low-power balanced performance`
- Live GPU-only compute workload (`PHPC ~25.5W < 30W` target): entering `low-power` armed `clpc_cap_mw=30000` at `L0` without unnecessary throttling (`effective S8`); restoring `balanced` cleared `clpc_cap_mw=0`.
- Live combined GPU compute FMA + 8 CPU threads (`PHPC > 30W` target):
  - Phase 1 (`balanced`, 10s): `PHPC=38.33-41.34W`, `Pmax=4056MHz`, `demand S8`, `effective S8`, `clpc_cap_mw=0`, `clpc_cap_level=0`, `limit=S8`.
  - Phase 2 (`low-power`, 20s): `Pmax=2808MHz`, closed-loop cap actively modulated `clpc_cap=26250mW(L1) limit=S7` <-> `clpc_cap=22500mW(L2) limit=S6`, stepping `effective` between `S6`/`S7` and regulating `PHPC` down into `24.28-30.49W` around the `30.0W` target.
  - Phase 3 (restore `balanced`, 10s): immediately restored `clpc_cap=0mW(L0) limit=S8`, `effective S8`, `Pmax=4056MHz`, `PHPC=37.25-39.76W`.
  - 6627 compute iterations completed cleanly, `sensor_errors=0`, 0 GPU faults.
