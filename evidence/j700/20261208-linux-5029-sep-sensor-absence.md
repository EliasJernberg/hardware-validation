# Linux #5029 non-Touch-ID MacBook Neo module test

The PR author reports a J700 T8140 base SKU without Touch ID, using Linux 7.3.0+ and a patched apple-sep.ko. The firmware handoff left the fingerprint sensor SPI controller disabled. The report is attached to Linux PR #5029 at ad10df0bf44dec90d6b95bf0ef59e1bb8393cee3. The report does not give the tested module's commit or digest.

The driver reported Touch ID absent and did not publish /dev/sep-bio. The other SEP device nodes remained present, the keystore opened, the keybag and hwrng were available, and readiness took 1,451 ms. There were zero SEP warning or error lines. One five-second RTC wake from s2idle passed. The ioctl and bio shim test suites passed 8/8 and 2/2.

This result covers a machine without a sensor. A present sensor whose probe is delayed is outside this run.

[Contributor's J700 test report](https://github.com/aurora-silicon/linux/pull/5029)
