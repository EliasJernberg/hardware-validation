# mesa#1826 (`393d85469fd62fc0e42509f2b51bda514b10c87f`) exact-head `k114s` (M5 Pro) zero-reboot overlay validation

- **PR**: `aurora-silicon/mesa#1826` (borealis: fix ray-tracing stack overflow, rebase wrap, stage bitmasks, and null guards)
- **Exact head**: `393d85469fd62fc0e42509f2b51bda514b10c87f`
- **Artifact**: `aurora-silicon/cloud-build` run `47607402172` (`mesa-overlay-393d85469fd6-fc45-aarch64.tar.zst`)
- **Binary SHA-256**: `libvulkan_asahi.so=8f2df8ab7ea19f973a975b8e4130fac1cfefc22733f77a982c30cf9be9cae2d5`, `libgallium=3575b688471f52740a7ff2f886ab47259273cfbfdcfccccf7d827d1222c33fca`
- **Tainted**: no (our own bare-metal `gpubench-vk` measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`k114s` (MacBook Pro 14" M5 Pro OLED, `T6050` / `G17S`)**: PASS (`k114s.log`, zero-reboot Borealis Vulkan `render.light` d1 `130.21 us/submit` / d4 `30.07 us/submit`, `render.heavy` d4 `123.76 us/submit`, `compute.edge` d4 `139.35 us/submit` `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`, no reboot / no sleep).
