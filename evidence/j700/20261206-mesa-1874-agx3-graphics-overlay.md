# Mesa #1874 (asahi/compiler AGX3 graphics program) exact-head overlay on J700 (A18 Pro, T8140, G17P B1)

Zero-reboot Aurora Fedora Remix 45 overlay `36db8a5c43e9b6d8109b9ea67f4d45d348eab36a` (run `https://github.com/aurora-silicon/mesa/actions/runs/47627943670`, tarball SHA-256 `5cbc245e961e0f99344645f747e47ed96dbbc5ddf07ef0b18a93d1efdc346961`) on production kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, speakers silent. Verified `src/asahi/compiler/agx3_graphics_program.c` and `src/asahi/compiler/test/test-agx3-graphics-program.c` match PR `#1874` head `6351c9e3b359648bc473859d478e6479495e4174` with 0 diff bytes and exact git blob SHAs.

- **Borealis Vulkan** (`libvulkan_asahi.so` `1c743fa38cbb`, `LD_DEBUG=libs` confirmed): `Apple A18 Pro (G17P B1)`, `Mesa 26.3.0-devel (git-36db8a5c43), Borealis`, API `1.4.363`; `gpubench-vk` `submit.empty` (1.18M submits), `compute.light` (87.7k submits), `render.light` (46.0k submits), and `render.heavy` (56.0 Gpix/s, 2.1k submits) all `status=ok`.
- **Health**: `DMESG_FAULT_DELTA=0`, `SELinux=Enforcing`, `FAILED_UNITS=0`, no reboot, staging cleaned.

Local traces: `traces/gpu/20261206-test-rows-b-mesa1874-j713-j700/` (`tainted: no`).
