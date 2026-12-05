# 20261206-test-rows-b-mesa1776 (`mesa#1776` `5af3fca8a27b`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1776` at exact head `5af3fca8a27b5a9e42af5a6ec6db020af31f7684` (`cloud-build` run `47581393307`, `libvulkan_asahi.so` SHA256 `c35027f8ccd33bb85134fb7a7321137333aa20262ecf25341b11d97967146fe5`, `libgallium-26.3.0-devel.so` SHA256 `45e9733dc742f8e63ffa07969b21e476c586f19c973d51a72f17e2d4fe46fb50`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1776`, `aurora-silicon/hardware-validation`.
- **tainted**: no
