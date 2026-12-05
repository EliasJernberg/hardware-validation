# 20261206-test-rows-b-mesa1782 (`mesa#1782` `279955a6e1f6`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1782` at exact head `279955a6e1f63883afd8e4b007eeaa2d7d12c7a8` (`cloud-build` run `47582548666`, `libvulkan_asahi.so` SHA256 `8a1a1429dc615e938cef61f6ef74f2e88256223409e504b33a72fd24b7dca766`, `libgallium-26.3.0-devel.so` SHA256 `5423678caf586c79f886e504a7384dc3d7ad66aa638fd62a4493e486d3bae627`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1782`, `aurora-silicon/hardware-validation`.
- **tainted**: no
