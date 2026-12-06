# J616s Aurora Lily #112 Qwen4 Vulkan decode and verification

The [contributor](https://github.com/aurora-silicon/aurora-lily/pull/112) reports tests at current head `d73296c3de8b70036b27355dd91aad2a35190777` against main `95b7a95` on Mac16,7 (J616s, 20-core M4 Pro G16S) with Borealis, kernel `7.3.0-1-56-ARCH`, and `gpu_mem_limit_pct=84`.

All 49 selected Qwen GGUF, speculative decode, attention, and GDN tests passed. `lily-qwen38 selfcheck` passed on both `UD-IQ4_NL` and `UD-Q8_K_XL`.

The three-round interleaved benchmark reported median `UD-IQ4_NL` throughput of 27.97 to 64.94 tokens/s at a 512-token prompt and draft depth five, and 78.47 to 116.33 tokens/s at a 4,096-token prompt at the same depth. The 512-token run matched all 128 tokens at draft depth three. `UD-Q8_K_XL` at a 512-token prompt and draft depth three improved from 34.21 to 34.97 tokens/s.
