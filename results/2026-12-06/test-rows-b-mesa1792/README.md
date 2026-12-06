# 20261206-test-rows-b-mesa1792 (`mesa#1792` `7580b28f50b1`)

- **What**: Bare-metal zero-reboot Fedora 45 Borealis Vulkan overlay verification of `aurora-silicon/mesa#1792` at exact head `7580b28f50b145a17ec14207e488a5fc11c6dd44` (`cloud-build` run `47586546094`, `libvulkan_asahi.so` SHA256 `6bd84572a61d7869f04538bf729415f2f75128dad16f267ca1de864c2243b490`, `libgallium-26.3.0-devel.so` SHA256 `55380ae2752f572e1b58c94d3eabd8f7897bc45ef59387542bfee9273e747787`) on `j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`), stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `SELinux=Enforcing`, `FAILED_UNITS=0`, silent.
- **How captured**: `gpubench-vk` (`render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 CRC `27c79e6d` valid, `DMESG_FAULT_DELTA=0`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/mesa#1792`, `aurora-silicon/hardware-validation`.
- **tainted**: no
