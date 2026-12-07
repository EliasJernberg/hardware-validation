# Installer #365 read-only device-tree fallback on J316s

The contributor reports an exact-head native run at ddcdb6729cacb69d78c26b29cad81ca69e63553d on the J316s M1 Pro, Fedora Remix 45 AArch64, with kernel 7.3.0-f5f6446c0265-47515862135.1-aurora-edge.

The live whole-disk and Wi-Fi firmware readers resolved the ESP and firmware properties from /proc/device-tree/chosen. The contributor reports 194/194 passing selected host tests on the machine. This receipt covers read-only property collection.

[Exact-head contributor report](https://github.com/aurora-silicon/aurora-installer/pull/365#issuecomment-7465615300)
