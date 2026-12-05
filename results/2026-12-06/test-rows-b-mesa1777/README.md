# 20261206-test-rows-b-mesa1777 (`mesa#1777` `1fe561e1f023`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1777` at exact head `1fe561e1f023f1aea673c287d4506059021f4abb` (`cloud-build` run `47581628500`, `libvulkan_asahi.so` SHA256 `61625355489a240fd009d5b715bd2bfb3863ef9b0d310eacbe99fe6f3f81de22`, `libgallium-26.3.0-devel.so` SHA256 `e05f66eb85b6601a65c751078c3673976a65c8eba4c1df3fa63ebf808ed63813`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1777`, `aurora-silicon/hardware-validation`.
- **tainted**: no
