# J700 Mesa render-pack allocation tests

The contributor reports running native render-pack test binaries on J700 for Mesa #2095 at `53136461fc2af378e4384efdde6865b619bef907`. The main suite ran 1,406 checks with zero failures. The slice allocation failure and transactional/null controls each passed six of six, and the standalone slice allocation test passed.

The row exercises the native test binaries, without a live render workload on the GPU.

[Contributor report](https://github.com/aurora-silicon/mesa/pull/2095)
