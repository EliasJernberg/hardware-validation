# Mesa #1772 sample masks and discard on J700

The J700 A18 Pro with G17P B1 ran exact Borealis
`ee89bae2846f945457d2a93885c7c3e24b8557b4` from cloud artifact
`15956514000`, compared head-to-head with the saved F44 ICD. The artifact
ELF SHA-256 was
`2115b30c2bfc8d6f1cdbc4df5c5290a0d8723e16a23cf189cdb45fa318c2a164`.
Sample-mask and discard CTS passed 16/16 on each arm. A separate 4× MSAA
render at 1080p returned CRC `668d6f0a` on both arms. No GPU faults or
driver warnings occurred, and the saved boot and default ICD were verified
after the overlay was removed.

A separate F45 exact smoke run on the same board passed render, compute
CRC `27c79e6d`, and 10/10 fresh Vulkan clients, with zero new GPU faults.
The G18-specific classifier was covered by host NIR tests.

[Directed J700 hardware report](https://github.com/aurora-silicon/mesa/pull/1772#issuecomment-7447098030).
[Exact merge and two-family smoke report](https://github.com/aurora-silicon/mesa/pull/1772#issuecomment-7447096381).
