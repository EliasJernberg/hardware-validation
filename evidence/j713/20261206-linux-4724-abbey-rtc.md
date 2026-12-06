# Linux #4724 Abbey RTC programming smoke on J713

The author reports that J713 (T8132, Abbey PMU, `rtc1`) running integrated UKI `7.3.0-m4lab-overnight-master+` with change `affb57576121` programmed a wake alarm two hours ahead. The epoch timestamp read back exactly, and the alarm was then cleared with zero kernel errors reported. This covers programming, readback and clearing while running. Probe preservation and an overnight wake remain to be tested on the target.

[Hardware test report](https://github.com/aurora-silicon/linux/pull/4724)
