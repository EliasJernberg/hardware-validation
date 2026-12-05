# 20261205-test-rows-b-mesa1770 (`mesa#1770` `6bff0fa61696`)

- **What**: bare-metal zero-reboot Fedora 45 Borealis Vulkan smoke on two families and Gallium EGL/GLES3 smoke on J616s of `aurora-silicon/mesa#1770` at exact head `6bff0fa61696c45bfa28071d6aa673d355d0a30a` (`cloud-build` run `47577129215`, `libvulkan_asahi.so` SHA256 `3c3ef73d39918a582250fdb5865fc517498f6cbd77e0f51e82675e3e8d5f53b6`, `libgallium-26.3.0-devel.so` SHA256 `0b83c31cd272aeaebaa020afeaefcddc4bcf5787a5e6eaa3ddc1f68bb43898f9`) on `j616s` (`T6040`/`G16S B1`) and `j700` (`T8140`/`G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1769_1770.sh` (`gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid + headless EGL/GLES3 `GL_VERSION`/`/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`).
- **Coverage**: Borealis render and compute passed on both Macs, with a matching compute CRC and zero new GPU faults. J616s initialized Gallium EGL/GLES3 and loaded the staged driver. J700 reported EGL/DRI2 initialization failure and the harness marked its Gallium check skipped.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1770`, `aurora-silicon/hardware-validation`.
- **tainted**: no
