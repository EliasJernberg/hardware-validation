# 20261205-test-rows-b-mesa1765 (`mesa#1765` `b5334db4de4c`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1765` at exact head `b5334db4de4c66b002607a301eaf89d8530a32b1` (`agx: align invariant depth caching between analysis and emission in agx_nir_opt_unswitch_affine_bounds`, `libvulkan_asahi.so` SHA256 `ec57f59bed72247375ed8a939a59cd2df2d9edd4f5021235b5dbf9dcf91e9c1b`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1765_1766.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1765`, `aurora-silicon/hardware-validation`.
- **tainted**: no
