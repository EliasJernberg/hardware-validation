# 20261205-test-rows-b-mesa1762 (`mesa#1762` `3bb5b8d6a291`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1762` at exact head `3bb5b8d6a2919e61a47e65e7eec1fd8a98c6155d` (`borealis: handle push inline uniform blocks and 64-bit descriptor sizing`, `libvulkan_asahi.so` SHA256 `0020a605b62f69e002f07a6e48bfa19a786ca19875690a21e1f1f7286a33e94d`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1762_1758.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1762`, `aurora-silicon/hardware-validation`.
- **tainted**: no
