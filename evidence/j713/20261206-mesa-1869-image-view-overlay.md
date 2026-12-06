# Mesa #1869 (borealis image view) exact-head overlay on J713 (M4 Air, T8132, G16G B0)

Zero-reboot Aurora Fedora Remix 45 overlay `33f70ccf86e57d580ae3dc9e895bab535016fafd` (run `https://github.com/aurora-silicon/mesa/actions/runs/47627101822`, tarball SHA-256 `fd0ae772768c3f0e59ddda0e775bab9b2933bd9d1d47d3ea819df46435c09442`) on production kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, speakers silent. Verified `src/asahi/vulkan/hk_image_view.c` and `src/asahi/vulkan/tests/hk_vulkan_capture_replay.c` match PR `#1869` head `4d6b4413d6cfed96ada35766b071d9c921b92203` with 0 diff bytes and exact git blob SHAs.

- **Borealis Vulkan** (`libvulkan_asahi.so` `8536825fb903`, `LD_DEBUG=libs` confirmed): `Mesa 26.3.0-devel (git-33f70ccf86), Borealis`, API `1.4.363`; `gpubench-vk` `submit.empty` (1.18M submits), `compute.light` (70.6k submits), `render.light` (28.4k submits), and `mem.image` (1.93M alloc/free cycles) all `status=ok`.
- **Gallium Asahi GLES 3.2** (`libgallium-26.3.0-devel.so` `16f40b8c93de`, `/proc/self/maps` confirmed via GBM `renderD128`): `OpenGL ES 3.2 Mesa 26.3.0-devel (git-33f70ccf86)`, FBO readback `RGBA=[64, 191, 128, 255]`, `glGetError=0`.
- **Health**: `DMESG_FAULT_DELTA=0`, `SELinux=Enforcing`, `FAILED_UNITS=0`, no reboot, staging cleaned.

Local traces: `traces/gpu/20261206-test-rows-b-mesa1869-j616s-j713/` (`tainted: no`).
