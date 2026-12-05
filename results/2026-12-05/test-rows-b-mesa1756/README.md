# 20261205-test-rows-b-mesa1756 (`mesa#1756` `9c20ae0e27d0`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1756` at exact head `9c20ae0e27d000b7380a0dcaf4fdae11ac9cb27e` (`libvulkan_asahi.so` SHA256 `2e206b0bc495f68ee6ea8a012f7938711bb9a86c49a009c2d195a42132b08c80`, `BuildID bb85c8aaf1ab9b5c386113f4189de7effdbb86ab`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1757_1756.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1756`, `aurora-silicon/hardware-validation`.
- **tainted**: no
