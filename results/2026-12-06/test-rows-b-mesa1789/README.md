# 20261206-test-rows-b-mesa1789 (`mesa#1789` `148acbbd06f4`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1789` at exact head `148acbbd06f4ef0a1a992ab547a10094b7838c87` (`cloud-build` run `47586069041`, `libvulkan_asahi.so` SHA256 `9103810ae0dc658113bde849795ac637d436d12b1675c9c11e66743767812a17`, `libgallium-26.3.0-devel.so` SHA256 `f97b8c0075b54bc2f4ba0f025dc961ea612b64dd3ee06de36be914cb63d10556`) on `j616s` (MBP 16" M4 Pro, `T6040` / `G16S B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1789`, `aurora-silicon/hardware-validation`.
- **tainted**: no
