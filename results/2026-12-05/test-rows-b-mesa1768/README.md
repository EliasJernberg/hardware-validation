# 20261205-test-rows-b-mesa1768 (`mesa#1768` `8be20a96aaeb`)

- **What**: 2-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1768` at exact head `8be20a96aaebcade6b229a32261c1e921c33b4ef` (`cloud-build` run `47576617587`, `libvulkan_asahi.so` SHA256 `7e45cbbab7a81c1fa48aa50aad29da37cc25a3bcba5155b707ab972ee9ab2cb9`) on `j616s` (`T6040`/`G16S B1`) and `j700` (`T8140`/`G17P B1`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1768.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on both Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1768`, `aurora-silicon/hardware-validation`.
- **tainted**: no
