# Linux #4691 chosen-property readers on J700

Contributor-reported guarded trial on a MacBook Neo (J700, T8140). The tested Linux PR head was a35aee7f86dc85c35af53534ecf0a858a6827b8f, kernel 7.3.0-j700-p4691, Stage 2 1.0.0b18-g16648d69 and firmware 26.6.2.

The live DT exposed legacy and renamed chosen properties, and the tested readers resolved the properties present in that tree. The session scanned out at 2408×1506 before and after deep sleep. The 10-second suspend-to-RAM cycle passed, Vulkan enumeration worked before and after, and the descriptor-pool conformance subset passed 6/6. PMP, CLPC, SEP, audio and Wi-Fi were present. Zero relevant driver warnings or failed units were reported. The contributor verified the return to the stock Fedora 44 kernel.

[Exact-head contributor test report](https://github.com/aurora-silicon/linux/pull/4691#issuecomment-7468625544)
