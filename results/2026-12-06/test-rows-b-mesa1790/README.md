# 20261206-test-rows-b-mesa1790 (`mesa#1790` `643c91e0478e`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1790` at exact head `643c91e0478e663590d38abfc7cd86396becffda` (`cloud-build` run `47585616480`, `libvulkan_asahi.so` SHA256 `fcd69f360cc64d7352dc7900c4bede093824d3b3d871d3309f1340ee31c9ca7c`, `libgallium-26.3.0-devel.so` SHA256 `9f4f31f8fc137b3d9ba7c67a8482e7537e65a04927229750c6cc64332961f00e`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1790`, `aurora-silicon/hardware-validation`.
- **tainted**: no
