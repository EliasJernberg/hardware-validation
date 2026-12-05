# Mesa #1778 Borealis overlay smoke on j316s

Core reported a native Borealis Vulkan overlay pass on j316s at Mesa head `8308844826379614716b1636769af0c6f441a9c2`. The two-family trial ran `render.light` and `compute.edge` with CRC `27c79e6d`, passed 10/10 short clients and reported zero dmesg errors. The build run provides a matching Mesa artifact. The report covers general render and compute smoke. The revised head and targeted shared-index sort remain unverified by this result.

[Core hardware report](https://github.com/aurora-silicon/mesa/pull/1778#issuecomment-7447401536) · [Exact overlay build](https://github.com/aurora-silicon/cloud-build/actions/runs/47580659793/artifacts/15958666216)
