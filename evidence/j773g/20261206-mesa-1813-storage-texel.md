# Mesa #1813 storage texel robustness on J773g

A loader-confirmed Borealis Vulkan overlay from exact `a4303d5a45ddb7ee5714bacff118c7a38c6d0878` ran on stock kernel `7.3.0-j773g-w4248`. Two compute runs covering in-range and out-of-range storage texel reads and writes produced zero load, store or guard errors. Both compute-chain benchmark depths validated. The contributor reported no GPU faults and verified the stock driver after cleanup.

[Contributor exact J773g result](https://github.com/aurora-silicon/mesa/pull/1813#issuecomment-7450226530)
