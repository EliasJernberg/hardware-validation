# J516s T6030 CPU thermal zone trial

The author of Linux #4556 describes a MacBook Pro 16-inch M3 Pro trial using
`t6030-j516s.dtb` at exact source `98dcd522c3d678c1c7fdb5034df681b9ffe0653f`
on kernel `7.3.0-f3822`. The CPU thermal zone registered with the power
allocator, bound both cpufreq cooling devices, and agreed with the existing
SoC die sensor. The GPU cooling device remained registered.

A 45-second CPU load reached 75.2 °C and both CPU cooling devices stayed at
state zero. An RTC s2idle wake restored the temperature readout, display and
Wi-Fi. The report lists zero thermal, hwmon, cpufreq and SMC errors. The run
covers registration, below-trip behavior, and resume.

[Author's J516s DTB and thermal trial](https://github.com/aurora-silicon/linux/pull/4556)
