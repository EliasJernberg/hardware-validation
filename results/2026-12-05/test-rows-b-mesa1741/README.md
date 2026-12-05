# 20261205-test-rows-b-mesa1741 (`mesa#1741` `343f8395d42f`)

- **What**: 2-family bare-metal zero-reboot Borealis Vulkan overlay verification of `aurora-silicon/mesa#1741` at exact head `343f8395d42f8bf25c3bcb350cf76c695c64d5b8` (`libvulkan_asahi.so` SHA256 `be8a0a4ded4d1202d740cf18386ea5d133629907f7db972cc46559e44fec3858`, `BuildID 46e0bd07ca6e60c2061a835679186432f8c85715`, `GLIBC_2.38`, zero `libLLVM`) on `j700` (`T8140` / `G17P B1`, AGX3B) and `j713` (`T8132` / `G16G B0`, AGX3B), Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, silent.
- **How captured**: `run_mesa1741_xart7.sh` with sole ICD manifest (`VK_ICD_FILENAMES` + `VK_DRIVER_FILES`) running `gpubench-vk` `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 (CRC `27c79e6d`), plus `dmesg` GPU fault delta (`0` on both Macs).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1741`, `aurora-silicon/hardware-validation`.
- **tainted**: no
