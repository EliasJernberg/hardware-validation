# Mesa #2055 Vulkan overlay on J316s

NIGHTLY-CUT cross-built Mesa 210ef6a85c3778da96ba100d1705bd4f698a6d10 for AArch64 and used an isolated Vulkan overlay on the saved kernel of a J316s M1 Pro. The eight-workload comparison included queue depths 1 and 4. Verification passed 4/4 with zero kernel GPU faults. This run exercised native AArch64 Vulkan and did not execute the i686 FEX guest regressions.

[PR and test context](https://github.com/aurora-silicon/mesa/pull/2055)
