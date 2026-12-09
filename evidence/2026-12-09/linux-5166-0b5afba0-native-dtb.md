# Linux #5166 native device-tree compilation on J473 and J316s

The two native arm64 hosts used DTC 1.8.1 to compile and decompile DTBs at Linux `0b5afba009fce3f2d1f1fdfcc19abd93e21395e5` and its PR base `8382da4c4946ca6d72366b0a99dc1d43d9b0de39`. Each DTB matched byte-for-byte across the two hosts. Tainted evidence: no. [Exact-head comparison](https://github.com/aurora-silicon/linux/pull/5166#issuecomment-7538820971)

| DTB | Result | Exact-head SHA-256 |
| --- | --- | --- |
| `t8132-j713.dtb` | Added only the microphone IOMMU stream at the audio node | `d0d0bc66d03e13c788169c92a3d25ac63a0db06ca0d02210d1fca7b6981d3de3` |
| `t8132-j715.dtb` | Added only the microphone IOMMU stream at the audio node | `982dc51823015e0e053d0bb8cb2d683d5613544f75e6e5346a91d572b476bc32` |
| `t8132-j773g.dtb` | Byte-identical to the base | `27c9f7924d6d18eab96632fa8d41b9d17785e2d4eb5bad92a548a8c4f55ab0ca` |

The result covers compilation and DT structure on the two build hosts. The exact candidate's microphone runtime and speaker-safe provisioning are separate results.
