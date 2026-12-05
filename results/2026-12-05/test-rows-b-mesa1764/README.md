# 20261205-test-rows-b-mesa1764 (`mesa#1764` `97aa23123bf5`)

- **What**: 3-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1764` at exact head `97aa23123bf5b3772e5a147f37614cdf86f7d31a` (`agx: fix dangling sum phis, vector Abel summands, and jump preheaders in agx_nir_opt_factor_loop_mac`, `libvulkan_asahi.so` SHA256 `d8869db206357929b946b92fc966a272d7e3bfdec6251d627f3ebfaa073001d7`, `GLIBC_2.38`, zero `libLLVM`) on `j616s` (`T6040`/`G16S B1`), `j700` (`T8140`/`G17P B1`), and `j713` (`T8132`/`G16G B0`), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1764.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d` valid), `DMESG_FAULT_DELTA=0` on all 3 Macs.
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1764`, `aurora-silicon/hardware-validation`.
- **tainted**: no
