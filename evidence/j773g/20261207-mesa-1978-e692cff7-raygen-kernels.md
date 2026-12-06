# J773g Mesa #1978 per-raygen kernel validation

The [maintainer's J773g report](https://github.com/aurora-silicon/mesa/pull/1978) identifies Mesa `e692cff72d9786140dc2277236ae283e679b4ca7` on the M4 Mac mini (G16G B0), running Linux `7.3.0-j773g-w4248`. All 599 supported Vulkan ray-tracing pipeline cases passed, with zero failures and zero reported GPU faults.

The pass count comprises 105 miscellaneous, 30 trace-rays command, 262 shader-binding table, 192 multithreaded pipeline-library compilation and 10 ray-generation pipeline-library cases. Fourteen cases were unsupported.
