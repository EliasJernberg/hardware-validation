# Mesa overlay qualification on J773g

Each row is an exact PR-head overlay run on the M4 G16G J773g. The receipts report zero new GPU faults or recoveries and preservation of the installed libraries.

| PR and tested head | Live coverage | Receipt |
| --- | --- | --- |
| #1817 `2bafd640265b204be25d68be90380dd044814f2b` | 5/5 OpenGL multi-batch, draw, transform-feedback and query-buffer cycles | [J773g report](https://github.com/aurora-silicon/mesa/pull/1817#issuecomment-7450841611) |
| #1820 `1984ad3512e5cead2780138c302c1bc1d5b9c6a1` | 5/5 OpenGL draw, conditional rendering, transform-feedback and query-buffer cycles | [J773g report](https://github.com/aurora-silicon/mesa/pull/1820#issuecomment-7450842153) |
| #1821 `2c5d26100cd229290db1a69d556ae543348f1416` | Vulkan large-loop matmul, compute-chain, conv2d and deferred rendering | [J773g report](https://github.com/aurora-silicon/mesa/pull/1821#issuecomment-7451057634) |
| #1822 `faccc708d5e36fd97a2157dd0f9eb793a73a33f5` | Vulkan compression, MSAA merge, compute and rendering | [J773g report](https://github.com/aurora-silicon/mesa/pull/1822#issuecomment-7451057955) |
| #1823 `27ce5815e16145099874e6a3e285205ba69d116f` | Vulkan concurrent SRAM, convolution, compute-chain, deferred rendering and large-loop matmul | [J773g report](https://github.com/aurora-silicon/mesa/pull/1823#issuecomment-7451058275) |
