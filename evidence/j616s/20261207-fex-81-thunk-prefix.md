# J616s FEX thunk rootfs prefix tests

The [FEX #81 author](https://github.com/aurora-silicon/fex/pull/81)
reports running Catch2 API tests on J616s M4 Pro with Linux 4 KiB
user pages. The new prefix suite passed 5/5 cases and 31/31
assertions after the fix, versus 12 failed assertions before it.
It covers Arch multilib, symlink-only and single-lib layouts,
alongside Fedora and Debian multiarch. The author also reports
passing existing API suites, with one expected Filesystem failure.
The review head was `86b22aef`; the test summary supplies no
separate running build identity.

The [author's follow-up for the replacement](https://github.com/aurora-silicon/fex/pull/81#issuecomment-7460156537)
reports 6/6 Catch2 cases and 37/37 assertions passing on M4 Pro
with 4 KiB user pages. The added case covers a traditional split
with real lib64 and auxiliary lib32. The corresponding PR head
was b33c984eefbf1517fcd8a235e3240004d470b4e8. The comment does
not identify the running FEX build separately.
