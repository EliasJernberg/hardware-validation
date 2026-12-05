# Vane #37 strict constant and division lowering on M4 and M5 Air

The author ran five exact `f7d0062e03352671f49608d4704660f497e062c2` workloads on M4 Air H16 (`7.3.0-air-m4-dc7718206cdb`) and M5 Air H17 (`7.3.0-air-m5-eb6d9ec180e8`). Results matched the simulator byte for byte and matched across both machines, with zero reported kernel errors. The cases span runtime and scalar division, nonuniform and channel constants, RMSNorm, RoPE reuse and causal SDPA. [Exact native report](https://github.com/aurora-silicon/vane/pull/37).

The author reports H16/H17 task counts of 9/9 for division, channel and RMSNorm, 12/12 for RoPE and 20/19 for causal SDPA. All five workloads exercised `compile-onnx --strict-verified`. [Workloads and receipts](https://github.com/aurora-silicon/vane/pull/37).
