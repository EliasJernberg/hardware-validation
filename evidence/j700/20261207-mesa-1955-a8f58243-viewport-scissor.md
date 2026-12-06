# J700 Mesa #1955 viewport and scissor replacement trial

The [contributor](https://github.com/aurora-silicon/mesa/pull/1955#issuecomment-7463550389) reports a pass at Mesa head `a8f582433b222d5e7bbb014814d9cd0cf3361c09` on MacBook Neo J700 (A18 Pro, G17P B1, kernel `7.3.0-7-1-ARCH`).

The Asahi suite built with DRM shim support passed 329 tests with zero failures and three skips. Both the G17P and G16G VS-only-push shim cases passed with the revised stream-validator expectations. The CPU upload benchmark also passed.

Live G17P Vulkan passed fast direct draw, bind-tail state changes with and without VS-only push, and all ten multi-viewport blend subcases. The live result covers J700. The G16G result in this report is from the shim suite.
