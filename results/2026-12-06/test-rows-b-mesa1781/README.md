# 20261206-test-rows-b-mesa1781 (`mesa#1781` `4aa0a76b17eb`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1781` at exact head `4aa0a76b17eb23944d1ca07551b2bc559c513aea` (`cloud-build` run `47581855384`, `libvulkan_asahi.so` SHA256 `cbc6b491c657936a509d49361fc7505b54d7d44b07ee5feb0909dc214bca1879`, `libgallium-26.3.0-devel.so` SHA256 `caca8136d976ffd30509c7cb589d84c17c2cd5310afe7436ea0054ee514cf52d`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1781`, `aurora-silicon/hardware-validation`.
- **tainted**: no
