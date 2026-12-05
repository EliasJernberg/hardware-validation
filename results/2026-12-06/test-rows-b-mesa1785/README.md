# 20261206-test-rows-b-mesa1785 (`mesa#1785` `845e0d786580`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1785` at exact head `845e0d7865805008f1509d4283c600d9a3e91dde` (`cloud-build` run `47584180230`, `libvulkan_asahi.so` SHA256 `0e0ec84ee8c7893338992992212673ab81c2bd21b00388b5c7c3d3242a8b0543`, `libgallium-26.3.0-devel.so` SHA256 `77498c68c463ee184a9950ec76b2a5703b4a63ee67adcd72fadc4f619dd2ec08`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1785`, `aurora-silicon/hardware-validation`.
- **tainted**: no
