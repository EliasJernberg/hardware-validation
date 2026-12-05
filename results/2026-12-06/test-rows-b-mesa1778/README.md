# 20261206-test-rows-b-mesa1778 (`mesa#1778` `ff687b3d59dc`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1778` at exact head `ff687b3d59dcc452afeff85f11ec255164e75064` (`cloud-build` run `47582547769`, `libvulkan_asahi.so` SHA256 `e7c30979f2b7779938aced36944a6bca371c8f4d630c34c00c2f501c4f8ddc56`, `libgallium-26.3.0-devel.so` SHA256 `051ee614c3201d31470f552578bc793f32f31fa791661dd5cf4b66e5122674a2`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1778`, `aurora-silicon/hardware-validation`.
- **tainted**: no
