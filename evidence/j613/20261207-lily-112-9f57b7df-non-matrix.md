# Aurora Lily #112 non-matrix testing on J613

- Tested Lily revision: `9f57b7df8ed9325e320dab462888ec354339a2ee`. Current PR head at readback: `d73296c3`.
- Target: MacBook Air M3, J613, T8122, G15G C0, Linux 7.3.0, Borealis Mesa `81ee322508`, 16 KiB pages.
- Result: The reporter observed 62/62 non-matrix Vulkan compute tests pass across Qwen GGUF, hyper-connections, QSA and split-Q8 attention. No GPU faults or kernel warnings, BUGs or oopses were reported.
- Scope: Historical Lily head and non-matrix unit cases only. The run did not include full-model benchmarks or matrix-unit cases, and its comparisons do not establish baseline Q8 cancellation parity.
- Source: https://github.com/aurora-silicon/aurora-lily/pull/112#issuecomment-7459136278
