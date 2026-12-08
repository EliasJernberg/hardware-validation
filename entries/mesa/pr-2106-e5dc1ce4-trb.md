# mesa#2106 (`e5dc1ce4b19a`) — 2-Mac / 2-family (`J700` G17P AGX3B + `J713` G16G) Borealis Vulkan overlay PASS

- **PR:** https://github.com/aurora-silicon/mesa/pull/2106
- **Exact head:** `e5dc1ce4b19aaf64273be8a661b4cee093ac414d`
- **Overlay:** Namespace F45 run [`47948321995`](https://github.com/aurora-silicon/mesa/actions/runs/47948321995) (`SHA256SUMS` 2/2 OK; `libvulkan_asahi.so` sha256 `96b9ba6d11966b68d0f8d93c34e3ca578a51c377c96b7eb5971f55f7d684c4cf`, `Mesa 26.3.0-devel (git-e5dc1ce4b1), Borealis, derived from Honeykrisp`, strictly headless zero-reboot, zero GDM/display touches, built-in speakers silent).
- **J700 (`Apple A18 Pro (G17P B1)`, `apple,t8140`, `BOOT_ID=294049e0` unchanged):** `render.mdi` d1/d4 (CRC `06f8412a` valid) + `render.heavy` + `render.light` + `compute.light` + `AGX_MESA_DEBUG=spill` (`render.mdi` + `compute.light`) + `COMPUTE_CHURN_10X=PASS`, `DMESG_FAULTS=0->0 DELTA=0`.
- **J713 (`Apple M4 (G16G B0)`, `apple,t8132`, `BOOT_ID=2d1555d5` unchanged):** `render.mdi` d1/d4 (CRC `06f8412a` valid) + `render.heavy` + `render.light` + `compute.light` + `AGX_MESA_DEBUG=spill` (`render.mdi` + `compute.light`) + `COMPUTE_CHURN_10X=PASS`, `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-mesa2106/` (`tainted: no`, 0 serials).
