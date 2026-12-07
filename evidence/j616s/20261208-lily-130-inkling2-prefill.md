# J616s Aurora Lily #130 Inkling 2 Mini prefill

The contributor tested `d28d4997a81d1ae2d782810814c3b7daa36f31e4` on a Mac16,7 (J616s, M4 Pro, 20-core G16S) with Borealis and kernel `7.3.0-1-56-ARCH`. The selected GPU suite passed 34/34 cases, including grouped MoE, the FP16 SITU handoff, vector reduction and native BF16 dense GEMM. A 48-token greedy generation produced identical output to baseline `cb3f4bd`. [Contributor results](https://github.com/aurora-silicon/aurora-lily/pull/130)

Three same-machine ABBA rounds gave a median 606.4 → 655.8 tokens/s at 1,024 prompt tokens, 591.0 → 638.5 at 2,048, and 576.6 → 621.2 at 4,096. At 2,048 tokens, decode latency was 2.233 s on the baseline and 2.231–2.234 s on the candidate at the same draft acceptance. Coverage is specific to this GPU and model.
