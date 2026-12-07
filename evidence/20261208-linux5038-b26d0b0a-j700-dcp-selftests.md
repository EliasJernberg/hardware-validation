# Linux #5038 J700 native DCP selftests

GX-ROWS ran the DCP C and Python selftests on J700 at source revision `b26d0b0a7f1868819ef660a5a7bde82ac6fc672e` with native aarch64 Clang 23.1.5. All 107 runnable checks passed. The sparse checkout omitted the usb-kconfig check. The saved Aurora Edge kernel stayed running, with SELinux enforcing and zero failed units. [Exact-head test report](https://github.com/aurora-silicon/linux/pull/5038#issuecomment-7496966379)

The only change since `4e2446dd7d50` is the DCP selftest boot fixture `tools/testing/selftests/drivers/gpu/apple-dcp/boot.py`. The earlier guarded kernel boots on J615, J700 and J713 used the predecessor revision with the same kernel and DTS sources. [Revision comparison](https://github.com/aurora-silicon/linux/compare/4e2446dd7d50...b26d0b0a7f1868819ef660a5a7bde82ac6fc672e) · [Earlier kernel boots](https://github.com/aurora-silicon/linux/pull/5038#issuecomment-7489197009)
