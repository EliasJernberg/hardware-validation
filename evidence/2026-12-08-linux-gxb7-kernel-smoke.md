# GX-ROWS batch7 graphics, display, and Wi-Fi smoke tests

GX-ROWS tested matched DTBs on J615 (T8122), J700 (T8140), and J713 (T8132) with `7.3.0-aurora-gxb7` at `8407c22dba9160a06087e9ce2e4f3979394f67c3`, based on `ea0e8739eef5aee0193e061557d2dec579d8d226`. The four PRs shared only a host-test runner file. All three systems booted and displayed on the internal panel, passed 48 graphics draws across four contexts and 16 compute dispatches with verified readback, and reported zero kernel faults, Oops, or failed units with SELinux enforcing. J700 also completed a 12-second s2idle cycle. The three machines returned to their saved kernels.

| PR head | Coverage |
| --- | --- |
| #2849 `0bb82ecb0cafd19877aaf5088a7c1cd2d47cf9e4` | The J615 M3 completed 16 consecutive ES 3.1 compute dispatches and the interleaved graphics workload. [GX-ROWS result](https://github.com/aurora-silicon/linux/pull/2849#issuecomment-7489198367) |
| #3976 `209ec6fd6b2ba442bbbb51e4bfa6a95145323a07` | The J700 G17P completed the multicontext Borealis/Zink workload and s2idle. The run leaves interrupted submit and render-pool re-arm behavior unverified. [GX-ROWS result](https://github.com/aurora-silicon/linux/pull/3976#issuecomment-7489200598) |
| #3462 `9ca82703c38406aca731bc3c1df169f16bf4bd8d` | J615 and J713 ran the existing Broadcom Wi-Fi path. Live `awdl0` link behavior still requires a Centauri target. [GX-ROWS result](https://github.com/aurora-silicon/linux/pull/3462#issuecomment-7489199484) |
| #5038 `4e2446dd7d5035c9673b31a9efd70f097e078f34` | Internal DCP and eDP smoke passed on T8122, T8140, and T8132. The T6030 external DCP path remains outside this trial. [GX-ROWS result](https://github.com/aurora-silicon/linux/pull/5038#issuecomment-7489197009) |
