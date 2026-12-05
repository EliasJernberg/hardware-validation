# Linux #4608 J313 SMC hwmon-only retest

The contributor reports a live J313 retest at Linux head `adf40c073fc1f4d361d16cbe54592f5205c5a64a`. The revised DTS adds read-only SMC telemetry. It exposed 27 temperature and nine power channels, reported mTPL=0, showed a rail response in an eight-second load, and completed a ten-second s2idle cycle via the PMU RTC without macsmc-hwmon warnings. This receipt covers the sensor-only revision. CPU thermal policy was deferred. [Exact retest](https://github.com/aurora-silicon/linux/pull/4608#issuecomment-7445425645).
