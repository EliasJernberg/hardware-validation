# J714s AON PTD thermal-budget telemetry

The [J714s report](https://github.com/aurora-silicon/linux/pull/4878#issuecomment-7461745676)
identifies Linux #4878 head 7004c05d483cd6573a7d1024330d0873a2022742 in kernel 7.3.0-j714s-b13+.

A runtime DT overlay enabled the battery and budget records.
The driver probed and exposed a read-only power2_cap budget
alongside the existing battery voltage and power channels.
The budget remained readable at idle and under a 12-core load.
Module unload and overlay removal succeeded with no reported
alignment faults or kernel warnings.
