# mesa#2105 (`ca211ddf1a87`) — 2-Mac / 2-family (`J700` G17P + `J713` G16G) Borealis Vulkan overlay PASS

- **PR:** https://github.com/aurora-silicon/mesa/pull/2105
- **Exact head:** `ca211ddf1a87be489c5cb63a011a6f9d31aaa357`
- **Overlay:** Namespace F45 run [`47948315721`](https://github.com/aurora-silicon/mesa/actions/runs/47948315721) (`SHA256SUMS` 2/2 OK; `libvulkan_asahi.so` sha256 `f800a00f123e99df13d946c246b4672ddcc2e985e60d395aaee529d00ba86d7e`, `Mesa 26.3.0-devel (git-ca211ddf1a), Borealis, derived from Honeykrisp`, strictly headless zero-reboot, zero GDM/display touches, built-in speakers silent).
- **J700 (`Apple A18 Pro (G17P B1)`, `apple,t8140`, `BOOT_ID=294049e0` unchanged):** `render.mdi` d1/d4 (`65.60 Mdraws/s`, CRC `06f8412a` valid) + `render.heavy` + `render.light` + `compute.light` + `AGX_MESA_DEBUG=spill` (`render.mdi` + `compute.light`) + `COMPUTE_CHURN_10X=PASS`, `DMESG_FAULTS=0->0 DELTA=0`.
- **J713 (`Apple M4 (G16G B0)`, `apple,t8132`, `BOOT_ID=2d1555d5` unchanged):** `render.mdi` d1/d4 (CRC `06f8412a` valid) + `render.heavy` + `render.light` + `compute.light` + `AGX_MESA_DEBUG=spill` (`render.mdi` + `compute.light`) + `COMPUTE_CHURN_10X=PASS`, `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2105/` (`tainted: no`, 0 serials).
