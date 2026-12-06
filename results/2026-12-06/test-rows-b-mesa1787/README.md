# 20261206-test-rows-b-mesa1787 (`mesa#1787` `9d3539b14038`)

- **What**: 2-family bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1787` at exact head `9d3539b14038e3ae45b699c6f5e07b6f5666102f` (`cloud-build` run `47584802139`, `libvulkan_asahi.so` SHA256 `0918e85af610c649989207be660421fdae54ea190501c9e7e737cfe1ed464d93`, `libgallium-26.3.0-devel.so` SHA256 `192670cd662c855c3d7ae24d2de9146e3876e121ebb8bf55cdb89154801f2955`) on `j616s` (`T6040` / `G16S B1`) and `j700` (`T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification on `j616s`, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1787`, `aurora-silicon/hardware-validation`.
- **tainted**: no
