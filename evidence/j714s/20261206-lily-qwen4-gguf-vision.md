# J714s Lily Qwen4 GGUF vision

The author tested Lily `d3225221a1891ad948c3addc930825fa1f4e0e1f` on J714s
(MacBook Pro 14-inch, M5 Pro G17S B1, 64 GB) with Linux
`7.3.0-4789b55.j714s.fc44.aurora.aarch64` and Mesa Borealis. The targeted
vision, GGUF, configuration and server suites passed all 70 tests.

The separate real-projector run used `mmproj-BF16.gguf` (27 blocks). The
run produced 64 image tokens of width 2048, red-image RMS 0.0572 and
red/blue cosine similarity 0.8359. The author also reports successful
release build and binary checks. This receipt covers the Vulkan vision
tower on J714s.

Source [Lily #81 exact-head author report](https://github.com/aurora-silicon/aurora-lily/pull/81#issuecomment-7440156319).
