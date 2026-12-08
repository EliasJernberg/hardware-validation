# Mesa #2103 J773g regression checks

On J773g (M4 Mac mini, G16G B0) with kernel 7.3.0-j773g-w4248, Mesa head `05291be5ffd84d40165f9f22f9f715b96666b33b` passed 150 supported Vulkan dEQP cases spanning API smoke, basic compute, synchronization smoke and events, and render-pass draws. One compute case was unsupported. The run reported zero failures, warnings or new GPU fault messages. The host Asahi suite passed 283 tests. [Exact-head result](https://github.com/aurora-silicon/mesa/pull/2103#issuecomment-7499894926)

The G16G regression checks cover a different GPU from the new G17P path. The J700 and J713 overlay results are in [their separate receipt](https://github.com/aurora-silicon/hardware-validation/commit/0e1232c5c5dd75794b147f2b29dcf69e695c5ddd).
