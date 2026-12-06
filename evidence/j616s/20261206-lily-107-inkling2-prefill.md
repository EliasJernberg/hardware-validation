# Lily #107 Inkling 2 prefill on J616s

The contributor reports J616s M4 Pro (T6040) with Borealis Vulkan and
Lily `2c83563599b06d07e113de996293dd1557b611ff`. Kernel, Mesa and aura
builds are unspecified in the receipt.

- 41 of 41 Inkling 2 tests passed, including CPU comparisons for
  sliding-window and global attention.
- Greedy generation completed on a prompt over 256 tokens.
- Median of three interleaved pairs improved prefill throughput from
  448.3 to 479.9 tok/s at 512 tokens, 445.8 to 513.3 at 1024, and
  407.9 to 502.7 at 2048.
- All four SPIR-V variants passed compilation and validation.

[J616s test report](https://github.com/aurora-silicon/aurora-lily/pull/107)
