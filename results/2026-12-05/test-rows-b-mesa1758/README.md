# 20261205-test-rows-b-mesa1758 (`mesa#1758` `c2ce7f8e3402`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1758` at exact head `c2ce7f8e34029c1249f2944f34fab1af8c038b35` (`asahi,borealis: preserve 64-bit sizes in clears, host copies, and sparse paths`, `libvulkan_asahi.so` SHA256 `6074309ae7bee1660829429b53aff3e80eca4237a0a07b762e81bd1ec8e35227`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1762_1758.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1758`, `aurora-silicon/hardware-validation`.
- **tainted**: no
