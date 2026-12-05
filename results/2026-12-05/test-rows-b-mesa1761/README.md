# 20261205-test-rows-b-mesa1761 (`mesa#1761` `5691da6d9ce6`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1761` at exact head `5691da6d9ce62914897164fa98b7c4c9c96e5d30` (`agx: preserve swizzles and jump predecessors in agx_nir_opt_merge_nested_early_exits`, `libvulkan_asahi.so` SHA256 `79dff08131aa99325984181e0e6bd698b73e211e67e8f1b3b377612785682a65`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1760_1761.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1761`, `aurora-silicon/hardware-validation`.
- **tainted**: no
