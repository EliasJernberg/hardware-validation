# Mesa #1498 Borealis conformance and inference

J613 and J773g used overlays built from exact head
`cfb12ef7c9ce9603e8b83d9ec34cd02882be66d3` and base `106378190e8b`.
Each board kept the same running kernel across both builds.

- J613 (G15G C0) ran a 29,791-case dEQP-VK sample. Both builds produced
  16,174 passes and 13,617 skips with zero failures, crashes or timeouts.
  All outcomes matched case by case. The GPU benchmark mostly stayed flat.
  The reported heavy workload depth-four throughput difference tracked
  two clock states present on both builds.
- J773g (G16G B0) ran with soft faults enabled. Prompt processing (`pp512`)
  rose from 1266.24 to 1358.52 tokens/s (+7.29%). Token generation (`tg64`)
  was 139.24 versus 139.14 tokens/s. Deterministic logits were byte-identical,
  192/192 Vulkan backend operations passed on each build, and there were
  zero new GPU faults, timeouts or recoveries.

[J613 dEQP and benchmark](https://github.com/aurora-silicon/mesa/pull/1498#issuecomment-7505033263) · [J773g inference and correctness](https://github.com/aurora-silicon/mesa/pull/1498#issuecomment-7505339795)
