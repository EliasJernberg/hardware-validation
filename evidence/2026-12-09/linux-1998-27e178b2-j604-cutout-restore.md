# Linux #1998 native verification of the restored J604 cutout

J473 and J316s compiled the J604 and J713 DTBs at exact source `27e178b21712a26a4c5096f9a6eb2e7ed3fec26f` with DTC 1.8.1. Both hosts produced identical outputs. The J604 retained its panel cutout and added only the three SD card-detect properties. The J713 control DTB stayed byte-identical. Native host tests passed 42/42 on J316s and 20/20 for the non-Clang cases on J473. These are compiler and host-test results. Tainted evidence: no. [Exact-head report](https://github.com/aurora-silicon/linux/pull/1998#issuecomment-7540290531)
