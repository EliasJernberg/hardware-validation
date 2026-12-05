# 20261205-test-rows-b-mesa1766 (`mesa#1766` `60e51ed14650`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1766` at exact head `60e51ed1465017e3b3620898e4d7ead4b6497e76` (`borealis: guard descriptor layout sizing, mutable lists, and table reservation`, `libvulkan_asahi.so` SHA256 `eed25714a877d3a4ff6b8e19e466b06db3cb016f624e3b0d7eda62a1ed92bfe6`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1765_1766.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1766`, `aurora-silicon/hardware-validation`.
- **tainted**: no
