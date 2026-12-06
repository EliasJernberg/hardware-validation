# Lily #106 grouped BFloat16 MoE on J616s

The contributor reports 42 of 42 non-16x16 Qwen GGUF tests on J616s
M4 Pro (T6040), Borealis Vulkan, at Lily
`9769b971fa19ebe8489034694e160870656404fd` after forward-merging main.
Kernel, Mesa and aura builds are unspecified in the receipt.

The separate performance and validation run used earlier Lily
`315da193c32be52aa3403ca9400574c35668f264`. It reports 90 of 90
SPIR-V validations, seven grouped-MoE and overflow tests, and
2.50–7.00% higher prefill throughput in interleaved pairs.

[J616s test reports](https://github.com/aurora-silicon/aurora-lily/pull/106)
