# J516s (M3 Pro, T6030 / G15S B1) — 2026-12-06 `linux@main` + `mesa@aurora-wip` End-to-End Smoke

- **Kernel:** `7.3.0-m3-edac-m3-4827` (`origin/main` `50fdf603181c` + `#4819` `cb42de043a5c` + `#4827` `e85a341bc2d9` + `#4831` `12445097e1c8`, `boot_id 6555826c-9431-4e85-a04e-a9f81819d00a`, `Aura 1.0.0b17` stock `boot.bin`, `plasmalogin=active`, `wld0=UP`, `eDP-1=connected`).
- **Mesa overlay:** `origin/aurora-wip` (`0add961fb491`), built cleanly (`564/564`).

## Verified Results
- **Asahi GPU (`#4818` + `#4819` + `mesa@aurora-wip`):**
  - `DRM_IOCTL_ASAHI_GET_PARAMS`: `chip_id=0x6030`, `gpu_gen=15`, `features=0xc9626001fc07` — both `DRM_ASAHI_FEATURE_TILE_BUFFER_48K` (bit 46) and `DRM_ASAHI_FEATURE_FEW_PRIMITIVES` (bit 13) advertised.
  - Meson unit tests: 8/8 PASS (`agx3_pixel_core`, `asahi-vdm-state-update-core`, `hk_compute_pair_cache`, `asahi-g15s-gallium-query`, `asahi-g15s-gallium-vs`, `asahi-rt-bvh`, `agx_rt_bvh`, `agx_tests`).
  - Live Vulkan (`deqp-vk`, `asahi_devenv_icd.aarch64.json`): `draw.renderpass.linear_interpolation.*` 9/21 PASS (0 FAIL, 12 NS), `pipeline.monolithic.multisample.alpha_to_coverage.samples_4.*` 4/8 PASS (0 FAIL, 4 NS), `ray_query.builtin.flow.vert.*` 2/2 PASS, `ray_query.builtin.getintersectionbarycentrics*.vert.*` 2/2 PASS.
  - Live Gallium GLES3 (`deqp-gles3 --deqp-gl-config-name=rgba8888d24s8`): `draw_elements.indices.*` 8/8 PASS, `fragment_ops.random.*` 100/100 PASS (0 FAIL).
- **`apple_pmp` hwmon (`#4816`):** live on `hwmon0` (`PMP aggregate die hotspot` 54.5 C, `Ta000m` 46.75 C, `Te000m` 49.25 C, `Te001m` 46.5 C, `Tp000m` 47.25 C, `Tp001m` 51.25 C).
- **`apple-isp` (`#4817`):** bound on `2c8000000.isp` (`/dev/video0`, sensor `0x558`, setfile `apple/isp_1921_01XX.dat`), 5-frame live `v4l2-ctl --stream-mmap` capture OK.
- **AVD 4-codec hardware decode (`/dev/video14 [avd]`, `LIBVA_DRIVER_NAME=v4l2_request`, bit-exact NV12 MD5 vs CPU):**
  - H.264: `4aa6edfbc1a4791e7139689850b2af55` (SW == HW)
  - HEVC: `7c710a56bb827b729ff63c3686be09d2` (SW == HW)
  - VP9: `851c12d1d58b0fd10e7290ececb4a1d1` (SW == HW)
  - AV1: `08e4e8c9f84ebb130bb05e32993c3949` (SW == HW, pre- and post-`s2idle`)
  - Bare-metal KUnit: `apple-avd-*` 11/11 suites (100/100 PASS), `apple-ave-sizes` 2/2 PASS, `apple-ave-recovery` 6/6 PASS, `apple-qspi-nvram-policy` 20/20 PASS, `apple_sep` 21/21 PASS.
- **System / Storage / Audio / Suspend (`s2idle`):**
  - `nvme0n1` 64 MiB direct read OK; `AppleJ516` audio playback card 1 devices 0/1 present; SPI-NOR (`/dev/mtd0ro` via `spi-apple` `289104000.spi`) SHA-256 `4e71479b2a4d8fdda12418ffb222795b945922a3cad9cfaba09182141f04e9fb` deterministic across pre/post-`s2idle`.
  - Live `s2idle` (`sudo rtcwake -m freeze -s 8`): clean resume (`wld0=UP`, `eDP-1=connected`), post-resume AV1 decode and SPI-NOR read identical.
  - Zero post-boot runtime errors in `dmesg --level=err,crit,alert,emerg` (`POST_60S_ERRS=NONE`).

## Notes on `#4827` (AVE) and `#4831` (QSPIMC) on `J516s`
- `#4831` (`spi-apple-qspi`): `J516s` (`T6030`) physically uses `spi-apple` (`apple,t6030-spi` / `apple,t8103-spi`), not `spi-apple-qspi` (QSPIMC is present on `T8122`/`T8132`/`T6041`/`T8140`), so a real QSPIMC bare-metal row requires `minihw`/`neo`/`J615`/`J613`.
- `#4827` (`apple-ave`): `t6030-peripherals.dtsi` on `linux@main` enables `ave` (`2cd100000.video-encoder`), but stock `Aura 1.0.0b17` (`boot.bin`) keeps `dart_ave0`, `dart_ave1`, and `video-encoder@2cd100000` at `status = "disabled"` (live AVE requires an `Aura 1.0.0b19+` DTB handoff, or another lab Mac running `Edge`/`b19+`).
