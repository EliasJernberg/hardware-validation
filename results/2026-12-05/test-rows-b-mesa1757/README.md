# 20261205-test-rows-b-mesa1757 (`mesa#1757` `ca82a35d9786`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1757` at exact head `ca82a35d9786331789b8e21728859ab9c8dc3d67` (`libvulkan_asahi.so` SHA256 `9ad7482701d622524ee80d88422a40f5b74ab8cc5aa458a800767a4590b8c93e`, `BuildID caeed2aa9bc5ab85b0de671a4773824861e65521`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1757_1756.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1757`, `aurora-silicon/hardware-validation`.
- **tainted**: no
