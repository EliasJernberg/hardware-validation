# 20261206-test-rows-b-mesa1793 (`mesa#1793` `020d1a2047eb`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1793` at exact head `020d1a2047ebf625165bc02d8fb33babc76346b2` (`cloud-build` run `47586566365`, `libvulkan_asahi.so` SHA256 `67fa78f06594f02eedabbb0c9ce687ef7302adfebeef2f74a8464027c4dded4b`, `libgallium-26.3.0-devel.so` SHA256 `0698f4c9652b882c681549994066aeea2136a086fbade027e9e756712c99b17b`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1793`, `aurora-silicon/hardware-validation`.
- **tainted**: no
