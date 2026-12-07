# Mesa #2102 J714s query and compute stream validation

The contributor reported testing Mesa `095fac0872a969a6f970dc0817be963df020e454` on J714s with kernel `7.3.0-m5-pr67` and the Mesa shader cache disabled. All 5,180 supported CTS cases passed across API smoke, query reset-before-copy, occlusion queries and basic compute pipelines. One additional basic compute case was reported as unsupported. No test failures or warnings were reported. [Exact-head test report](https://github.com/aurora-silicon/mesa/pull/2102)

The contributor also reported that a headless 2560×1440 DXR benchmark increased mean GPU busy time from 79.38% to 93.6% and throughput from 66.629 to 67.691 FPS, with no GPU faults or thermal clamps.
