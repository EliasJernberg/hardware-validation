# Aurora Lily #152 native BF16 range fallback

The exact candidate `4bd5db80fd41b4b4c1bfefe46650aec58251e19a` passed the Vulkan `sgemm_part_bf16_m8_range_fallback_preserves_bf16_range` regression on K114s (M5 Pro G17S), with the signed Fedora 44 Borealis 26.3.0-39 ICD. The test covers the reported `0x1.4p-23` input against a unit Q8_0 weight in wide and small shapes, plus overflow, underflow and mixed-range controls. Tainted evidence: no. [Exact-head ISSUE-BURNDOWN receipt](https://github.com/aurora-silicon/aurora-lily/pull/152#issuecomment-7524771657)

The candidate ARM64 executable hash was `d94b73e15de97efd0c3b17dfe448ef06077cfbb8af438221ac7f9ab8433d936c`. The saved boot used Linux `f5f6446c0265`, Aura Stage 2 `1.0.0b19` and U-Boot `5c0d5fe1a222`. The boot ID stayed the same, SELinux stayed enforcing, and the test produced zero kernel errors or failed units.

The separate GLM and AudioTower checks reproduced the previously reported values and remain tracked in their own issues.
