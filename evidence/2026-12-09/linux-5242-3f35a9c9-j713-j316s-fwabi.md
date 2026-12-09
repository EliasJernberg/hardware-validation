# Linux #5242 native sleep-list checker

J713 and J316s ran the native ARM64 tools at exact source `3f35a9c9377ccc375b2136268c64bb256b17a103` on their installed kernels. On each host, the checker matched 4/4 power-state lists against the device tree, all ten firmware ABI test suites passed, and the strict sweep reported zero failures or warnings. The native runs exercised host tools. Tainted evidence: no. [Exact-head test report](https://github.com/aurora-silicon/linux/pull/5242#issuecomment-7539921032)
