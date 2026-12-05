# 20261206-test-rows-b-mesa1786 (`mesa#1786` `bdb6168cc76c`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1786` at exact head `bdb6168cc76c62da52ecb42a6726a9ff19ba1dad` (`cloud-build` run `47584606949`, `libvulkan_asahi.so` SHA256 `b71a8f16324ecb3eb09ca94efa8b6b34196945394e6ef2e044285d39c06dce00`, `libgallium-26.3.0-devel.so` SHA256 `9dbe12ffeb8c5df1192f1f6dcc310e2ed5c8a01aae4f574b62864304a91b2b21`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1786`, `aurora-silicon/hardware-validation`.
- **tainted**: no
