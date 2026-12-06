# 20261206-test-rows-b-mesa1791 (`mesa#1791` `f90158e5dba4`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1791` at exact head `f90158e5dba4667eff145013b92182655e03d6d2` (`cloud-build` run `47586525726`, `libvulkan_asahi.so` SHA256 `1c9d62405d604afd8facd1bdbf412f3e4b686493b7f22ec137832adf3c677f02`, `libgallium-26.3.0-devel.so` SHA256 `3cd43fc54071242aee169054bcce0d6ed2bb5e9280ee39c8fab7c83369727d7e`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1791`, `aurora-silicon/hardware-validation`.
- **tainted**: no
