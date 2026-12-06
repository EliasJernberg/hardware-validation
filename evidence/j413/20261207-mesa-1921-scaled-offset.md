# J413 scaled-offset Vulkan verification

The [J413 report](https://github.com/aurora-silicon/mesa/pull/1921#issuecomment-7462156647)
identifies Mesa #1921 head 91edcf84a8832e117c13fd5fe817fc65b205d33a
on an M2 Air. The Asahi test suite recorded 268 passing tests and
two skips. The live Vulkan overlay matched all 4,096 elements in
each of 20 compute dispatches, including boundary inputs,
mismatched factors, and SSBO addressing. The report records no
new GPU faults.
