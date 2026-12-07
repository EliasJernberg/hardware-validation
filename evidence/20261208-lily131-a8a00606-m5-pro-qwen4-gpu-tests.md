# Aurora Lily #131 M5 Pro Qwen4 GPU verification

The contributor reports a clean release build and 9/9 targeted GPU and SPIR-V capability tests in 0.67 seconds on Lily `a8a00606c2b1f30bafb53f0d195973ad314774b5`. The machine used an M5 Pro with 20 GPU cores, Linux, Borealis Vulkan and `gpu_mem_limit_pct=80`. The report gives the driver family. The board code and the kernel and Mesa commits were unreported. [Contributor results](https://github.com/aurora-silicon/aurora-lily/pull/131)

The INT8 BF16 regression exercised zero, 2⁻⁹⁹, ±2⁻¹⁰⁰, ±2⁻¹²⁶ and 2¹¹⁰. The reported outputs for ±2⁻¹⁰⁰ were BF16 `0x1080` and `0x9080`, and ±2⁻¹²⁶ produced `0x0380` and `0x8380`. The suite also covered multi-part Q8_0 GEMM, Q6_K grouped verification, router grouping, the SwiGLU and hyper-connection fusions, and capability isolation for non-matrix hardware.

The full-model 17/17 greedy result and 4,096-token prefill / 64-token decode comparison belong to [the preceding a76da530 run](20261208-lily131-a76da530-m5-pro-qwen4.md). The contributor left the full-model benchmark and greedy run pending for this revision because another process held the model lock.
