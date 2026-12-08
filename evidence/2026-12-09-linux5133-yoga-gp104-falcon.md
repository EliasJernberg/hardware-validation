# Linux #5133 GTX 1080 NVDEC falcon enable before HWCFG read

The owner tested a GTX 1080 (GP104, VBIOS 86.04.60.00.73) USB4 eGPU on a
Lenovo Yoga running x86 Arch Linux 7.3.6. The candidate Nouveau module was
built from exact head `c6c303d4e5b222a5fdabb57a1e4325217b97d36f`
(srcversion `55177AE16CC890980C0345C`).

The module loaded with zero PRIVRING, MMIO read fault or oops lines after
the swap, the VBIOS PRE_OS restart still ran, NVK `vulkaninfo` worked and
the idle interrupt rate was 1/s. The previous module, gdm and the card LEDs
were restored afterwards. On this x86 host the VBIOS already enables NVDEC,
so this is the no-regression row for the GP104 Nouveau driver; the
fault-gone case (0x08412c on Apple hosts without a VBIOS run) still needs a
J473 row when the card moves back.

[Exact-head row](https://github.com/aurora-silicon/linux/pull/5133)
