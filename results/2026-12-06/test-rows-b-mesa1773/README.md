# 20261206-test-rows-b-mesa1773 (`mesa#1773` `33fc8b8434c5`)

- **What**: 2-family bare-metal zero-reboot Fedora 45 Borealis Vulkan + Gallium EGL/GLES3 overlay verification of `aurora-silicon/mesa#1773` at exact head `33fc8b8434c56b8848500dee699d4ee81864ad57` (`cloud-build` run `47579099041`, `libvulkan_asahi.so` SHA256 `a0b468a1fdf87300cbd5ef8724aced5850c546aae5d45cadcbfb11a130e0ca65`, `libgallium-26.3.0-devel.so` SHA256 `08996088b6fdce5264cfa25cb07fa319084cd859889f8bcbe6101e0585de341f`) on `j616s` (`T6040` / `G16S B1`) and `j700` (`T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa_cb_2fam.sh` (`gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid + headless EGL/GLES3 `GL_VERSION`/`/proc/self/maps` staged `libgallium` verification on `j616s`, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1773`, `aurora-silicon/hardware-validation`.
- **tainted**: no
