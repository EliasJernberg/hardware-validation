# mesa#2099 (`e06da3bbdfeb`) — 2-Mac / 2-family Borealis Vulkan normal + spill PASS

- **PR:** https://github.com/aurora-silicon/mesa/pull/2099
- **Exact head:** `e06da3bbdfeb7550c94bc1c697de7677655121f2`
- **Overlay:** Namespace F45 [`47927518713`](https://github.com/aurora-silicon/mesa/actions/runs/47927518713) (`mesa-overlay-e06da3bbdfeb-fc45-aarch64.tar.zst`, `SHA256SUMS` OK)
- **Sole ICD library:** `libvulkan_asahi.so` sha256 `1427a4fed91150d597321d401138e8094c9dc6abd03e8d010b814356f9c66f61` (`git-e06da3bbdf`)
- **Mode:** Zero-reboot userspace overlay via generated sole-ICD `VK_DRIVER_FILES` + `LD_LIBRARY_PATH`; built-in speakers silent; `SELinux=Enforcing`; `failed=0`.
- **Results (all PASS, `DMESG_FAULTS=0->0 DELTA=0`, `CHURN=10/10`):**
  - `K114s` (M5 Pro, `T6050` / `G17S`, kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=1f2105ad`): `render.mdi` `98.2 Mdraws/s` (CRC `06f8412a` valid), `render.heavy` `268.1 Gpix/s`, `render.light` `30.4 us/sub`, `compute.light` `16.8 us/sub`, `AGX_MESA_DEBUG=spill render.mdi` `98.4 Mdraws/s` (CRC `06f8412a` valid), `spill:render.heavy` `268.1 Gpix/s`.
  - `J616s` (M4 Pro, `T6040` / `G16S B1`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`, `boot_id=5814e005`, `driverInfo = Mesa 26.3.0-devel (git-e06da3bbdf), Borealis, derived from Honeykrisp`): `render.mdi` `76.9 Mdraws/s` (CRC `06f8412a` valid), `render.heavy` `259.6 Gpix/s`, `render.light` `35.2 us/sub`, `compute.light` `21.5 us/sub`, `AGX_MESA_DEBUG=spill render.mdi` `77.0 Mdraws/s` (CRC `06f8412a` valid), `spill:render.heavy` `259.4 Gpix/s`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2099/` (`tainted: no`, 0 serials).
