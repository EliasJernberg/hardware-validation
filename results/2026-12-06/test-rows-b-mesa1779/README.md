# 20261206-test-rows-b-mesa1779 (`mesa#1779` `4fe4df41784a`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1779` at exact head `4fe4df41784ab8b3cb48ba36711c446bd59321bf` (`cloud-build` run `47581265776`, `libvulkan_asahi.so` SHA256 `5aa398c1f71602955ac6e4e0d71a4044b6c5329266906147b67896ec1552d5cf`, `libgallium-26.3.0-devel.so` SHA256 `99873e1b6135a345407c82c616402a5f1286a57186a7369fc64b608a00835f00`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1779`, `aurora-silicon/hardware-validation`.
- **tainted**: no
