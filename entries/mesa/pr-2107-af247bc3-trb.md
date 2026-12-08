# mesa#2107 (`af247bc3b72f`) — 2-Mac / 2-family (`K114s` G17S direct target + `J700` G17P) F45 overlay Borealis PASS

- **PR:** https://github.com/aurora-silicon/mesa/pull/2107
- **Exact head:** `af247bc3b72fba293bcdda5f7102afcdc3ff75bb`
- **Overlay:** F45 Namespace run `47983301412` (artifact `16132908473`, tarball sha256 `5bd6e7321f6bc76b`, `libvulkan_asahi.so` sha256 `ee1209960bb86dde233c809ac9e5b550c74b21b06d5f0509c7593e20af8b21ba`, `Mesa 26.3.0-devel (git-af247bc3b7)`, zero reboots, built-in speakers silent).
- **K114s (`Apple M5 Pro`, `T6050`/`G17S`, direct M5 target, `boot_id=7e960893`):** **PASS** — normal `render.mdi` d1/d4 `26.56`/`97.94 Mdraws/s` (CRC `06f8412a` valid), `render.heavy` d1/d4 ok, `compute.light` d1/d4 ok, `compute.edge` d4 ok; `AGX_MESA_DEBUG=spill` `render.mdi` d1/d4 `26.59`/`97.98 Mdraws/s` (CRC `06f8412a` valid), `compute.light` d1/d4 ok; `10x` MDI+compute churn PASS; `DMESG_FAULTS=1->1 DELTA=0`.
- **J700 (`Apple A18 Pro`, `T8140`/`G17P B1`, `boot_id=96ba6fbd`):** **PASS** — normal `render.mdi` d1/d4 `19.02`/`66.03 Mdraws/s` (CRC `06f8412a` valid), `render.heavy` d1/d4 ok, `compute.light` d1/d4 ok, `compute.edge` d4 (CRC `27c79e6d` valid) ok; `AGX_MESA_DEBUG=spill` `render.mdi` d1/d4 `19.09`/`65.86 Mdraws/s` (CRC `06f8412a` valid), `compute.light` d1/d4 ok; `10x` MDI+compute churn PASS; `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2107v2/` (`tainted: no`, 0 serials).
