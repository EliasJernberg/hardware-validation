# 20261206-test-rows-b-mesa1788 (`mesa#1788` `778671fd969c`)

- **What**: 2-family bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1788` at exact head `778671fd969caae25c8a219dd8c5ca4b41e539d2` (`cloud-build` run `47584821716`, `libvulkan_asahi.so` SHA256 `ac10e09194eae162ff3189ed319d9129b97aeef4f8fcb83647294a0a664cca12`, `libgallium-26.3.0-devel.so` SHA256 `30509ed96cc734f06272b979b575855996d10a726cf76c192f93818b225e6f88`) on `j616s` (`T6040` / `G16S B1`) and `j700` (`T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid) + headless EGL/GLES3 `GL_VERSION` / `/proc/self/maps` staged `libgallium` verification on `j616s`, `DMESG_FAULT_DELTA=0`.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1788`, `aurora-silicon/hardware-validation`.
- **tainted**: no
