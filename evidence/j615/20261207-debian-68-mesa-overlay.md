# Debian Aurora #68 Mesa overlay on J615

NIGHTLY-CUT tested the Mesa source pinned by Debian Aurora PR head da31837f7e2d5b204de52248b35dd038a153c9b6. The 15-inch MacBook Air M3 (T8122) ran the shipped EDGE kernel f5f6446c0265. The same-boot ABBA compared the installed Mesa build from 932669a5 with a userspace overlay built from 73256d5c5e0b4b68b30fd657dd789994744019ec.

Eight Vulkan workloads ran at queue depths 1 and 4. Four verification workloads passed and no GPU faults were recorded. Tile reduction was 1.50× to 2.05× faster and 1080p fill was 1.28× to 1.50× faster. Debian package build and installation sit outside this overlay test.

[Author report](https://github.com/aurora-silicon/debian-aurora/pull/68)
