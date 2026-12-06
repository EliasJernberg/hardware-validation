# Mesa #1818 cooperative workload on J773g

A loader-confirmed Borealis overlay at exact `599cf0e4a3e95d04a803cef5bf45fa6e6c1b6e46` ran on stock kernel `7.3.0-j773g-w4248`. Both large-loop matmul sizes matched CPU CRCs, and compute-chain, convolution, deferred-render and concurrent SRAM benchmarks validated. The contributor reported zero GPU errors or recoveries and verified stock afterward.

These results cover the workloads executed on this overlay. They do not establish that the scheduling search is unchanged for ordinary flat-load shaders.

[Exact result](https://github.com/aurora-silicon/mesa/pull/1818#issuecomment-7450632986)
