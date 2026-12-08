# Linux #5121 DPMS KUnit on J516s

The contributor booted `66fd5d7b990f6b849634255c6910d8e82250e2d8` on a
J516s M3 Pro (T6030) with kernel `7.3.0-m3kwq+` and `kunit.enable=1`.
`apple-dcp-s2r-pmc` passed 24/24 tests and `apple-dcp-t6041-wake` passed 4/4.
The contributor reported zero workqueue warnings across both suites,
compared with 20 and 19 warnings respectively in the original fixtures.

The internal eDP display was live at 3456×2234. One s2idle cycle completed
without new warnings on the same test kernel.

[Contributor native results](https://github.com/aurora-silicon/linux/pull/5121)
