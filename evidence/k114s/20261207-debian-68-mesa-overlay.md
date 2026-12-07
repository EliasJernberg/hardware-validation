# Debian Aurora #68 Mesa overlay on K114S

NIGHTLY-CUT tested the Mesa source pinned by Debian Aurora PR head da31837f7e2d5b204de52248b35dd038a153c9b6. The MacBook Pro M5 Pro (T6050) ran the shipped EDGE kernel f5f6446c0265. The same-boot ABBA compared the installed Fedora Mesa build with a userspace overlay built from 73256d5c5e0b4b68b30fd657dd789994744019ec.

Eight Vulkan workloads ran at queue depths 1 and 4. Four verification workloads passed and no GPU faults were recorded. Convolution was 12% to 14% faster; depth-one descriptor search GPU time was 212 µs versus 215 µs. Debian package build and installation sit outside this overlay test.

[Author report](https://github.com/aurora-silicon/debian-aurora/pull/68)
