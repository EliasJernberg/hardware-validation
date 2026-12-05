# 20261205-test-rows-b-mesa1760 (`mesa#1760` `fc79eeec559a`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1760` at exact head `fc79eeec559abe5eef11b98647d4c7f1670d1022` (`agx: exclude dead defs from agx_nir_opt_guard_selected_loads slice`, `libvulkan_asahi.so` SHA256 `f31b0163f501552823e6504426f62cb886997694dcbfcbe187824eff4dec3a89`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1760_1761.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1760`, `aurora-silicon/hardware-validation`.
- **tainted**: no
