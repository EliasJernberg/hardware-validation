# 20261205-test-rows-b-mesa1769 (`mesa#1769` `23b20bcf82ff`)

- **What**: bare-metal zero-reboot Fedora 45 Borealis Vulkan smoke on two families and Gallium EGL/GLES3 smoke on J616s of `aurora-silicon/mesa#1769` at exact head `23b20bcf82ff3dffc7f36d82638a9a4072f579c5` (`cloud-build` run `47577108483`, `libvulkan_asahi.so` SHA256 `ee1ddc0b96648b47ca8fbedf2deba82e9c910623cb287e60e711dd2f2d229246`, `libgallium-26.3.0-devel.so` SHA256 `e91ab3c7d63dc712510bfa2fdc3cc0c2c631748c83ad3e1a1cd9d0966573c221`) on `j616s` (`T6040`/`G16S B1`) and `j700` (`T8140`/`G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1769_1770.sh` (`gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid + headless EGL/GLES3 `GL_VERSION`/`/proc/self/maps` staged `libgallium` verification, `DMESG_FAULT_DELTA=0`).
- **Coverage**: Borealis render and compute passed on both Macs, with a matching compute CRC and zero new GPU faults. J616s initialized Gallium EGL/GLES3 and loaded the staged driver. J700 reported EGL/DRI2 initialization failure and the harness marked its Gallium check skipped.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1769`, `aurora-silicon/hardware-validation`.
- **tainted**: no
