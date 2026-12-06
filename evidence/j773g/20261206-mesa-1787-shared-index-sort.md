# Mesa #1787 shared-index sort on J773g

The exact `9d3539b14038e3ae45b699c6f5e07b6f5666102f` Borealis overlay passed 81 filtered compiler checks and the directed shared-index sort compute probes on the M4 Mac mini. The accepted guard matched the CPU reference and a guard outside the optimization's supported forms preserved the original behavior in both controls. The native convolution, bindless UBO, chained compute and deferred-render controls passed. The report records zero GPU recovery or hang kills and verifies that the stock Mesa was restored.

[Exact native report](https://github.com/aurora-silicon/mesa/pull/1787#issuecomment-7448028759)
