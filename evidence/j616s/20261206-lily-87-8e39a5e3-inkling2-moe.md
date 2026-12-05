# J616s Aurora Lily #87 Inkling 2 grouped MoE

The [author's hardware report](https://github.com/aurora-silicon/aurora-lily/pull/87) identifies exact Lily revision `8e39a5e39c109a56796796757fe73c923f46a873` on M4 Pro J616s/T6040 running Borealis. It reports 16/16 selected tests, including all eight grouped-MoE input formats, 32- and 64-row chunking, partial output width and multi-chunk floating-point overflow replay. The report also records validation of all eight Vulkan modules.

With `Inkling-2-Mini-native` at 512-token prefill and 64-token decode, the three paired benchmark rounds report 298.1 to 381.9 prefill tokens/s against the dense-parent revision and decode holding at 33.2 tokens/s. The author reports a byte-identical 64-token greedy chat output. A kernel build ID and individual per-format results are absent from the report.
