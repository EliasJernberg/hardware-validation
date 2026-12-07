# mesa#2096 (`7a137afe5360`) — 2-Mac / 2-family Borealis Vulkan overlay PASS

- **PR:** https://github.com/aurora-silicon/mesa/pull/2096
- **Exact head:** `7a137afe53608c1b1373b5358da175407001fa55`
- **Overlay:** Namespace F45 [`47919769448`](https://github.com/aurora-silicon/mesa/actions/runs/47919769448) (`mesa-overlay-7a137afe5360-fc45-aarch64.tar.zst`, `SHA256SUMS` OK)
- **Sole ICD library:** `libvulkan_asahi.so` sha256 `0ae4d0dfaf8932a70853322fe930bf8723ca1632958f12c894e79cf3b2164771` (`git-7a137afe53`)
- **Mode:** Zero-reboot userspace overlay via generated sole-ICD `VK_DRIVER_FILES` + `LD_LIBRARY_PATH`; built-in speakers silent; `SELinux=Enforcing`; `failed=0`.
- **Results (all PASS, `DMESG_FAULTS=0->0 DELTA=0`, `CHURN=10/10`):**
  - `K114s` (M5 Pro, `T6050` / `G17S`, kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=1f2105ad`): `render.mdi` `99.5 Mdraws/s` (CRC `06f8412a` valid), `render.heavy` `268.1 Gpix/s`, `render.light` `30.1 us/sub`, `compute.light` `19.9 us/sub`, `AGX_MESA_DEBUG=spill render.mdi` `99.2 Mdraws/s` (CRC `06f8412a` valid).
  - `J700` (MacBook Neo A18 Pro, `T8140` / `G17P B1`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`, `boot_id=130434bb`, `driverInfo = Mesa 26.3.0-devel (git-7a137afe53), Borealis, derived from Honeykrisp`): `render.mdi` `66.0 Mdraws/s` (CRC `06f8412a` valid), `render.heavy` `63.4 Gpix/s`, `render.light` `33.8 us/sub`, `compute.light` `22.5 us/sub`, `AGX_MESA_DEBUG=spill render.mdi` `66.1 Mdraws/s` (CRC `06f8412a` valid).
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2096v2/` (`tainted: no`, 0 serials).
