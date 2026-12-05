# 20261206-test-rows-b-mesa1780 (`mesa#1780` `e30e80254bb6`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1780` at exact head `e30e80254bb6ca971eb0ffcf4c62de4c362d1113` (`cloud-build` run `47584261256`, `libvulkan_asahi.so` SHA256 `8a2d1c5c98ae01484edd25d583d34c87422866a2703a1b45702c5c15cdc43d00`, `libgallium-26.3.0-devel.so` SHA256 `dc4120ab5f7b53d73f63c9111e89e451ef0b3bcbaadfcdb082d2b2c96f125613`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1780`, `aurora-silicon/hardware-validation`.
- **tainted**: no
