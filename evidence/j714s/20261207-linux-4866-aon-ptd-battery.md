# J714s AON PTD battery telemetry

The [J714s report](https://github.com/aurora-silicon/linux/pull/4866#issuecomment-7461745123)
identifies Linux #4866 head 1f910f27ab46c19d4b565525ac3176c3238dc63a
in kernel 7.3.0-j714s-b13+. A runtime DT overlay enabled the
battery record. The driver probed and supplied voltage and battery
power readings at idle and under a twelve-core load. Module unload
and overlay removal completed with no reported warnings or faults.
