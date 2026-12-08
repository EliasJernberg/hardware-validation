# Linux #5135 J516s KUnit teardown and suspend

The contributor tested exact source
`5815cb7372d97fd9a050e633197d9448aaa8f02e` on J516s (M3 Pro) with
kernel `7.3.0-m3hv+`. All 23 `cd321x-mux` KUnit cases passed
without skips, notifier warnings or kernel errors. The test module
unloaded cleanly.

A guarded post-test s2idle cycle resumed successfully, with the
graphical login manager and wireless interface active and no kernel
warnings or errors. This row covers the test fixture on J516s.

[Exact-head J516s hardware receipt](https://github.com/aurora-silicon/linux/pull/5135#issuecomment-7514053419)
