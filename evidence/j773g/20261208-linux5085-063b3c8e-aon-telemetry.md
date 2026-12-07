# Linux #5085 J773g AON telemetry validation

The contributor reported testing Linux `063b3c8ea59b4c24bcd857e62d51d3c1b4500683` on J773g (M4 Mac mini). The AON hwmon device bound, and its 12.653 V reading agreed with the separate SMC reading of 12.649 V. Reported power increased from 5.97 W idle to 11.93 W under load. One s2idle and two deep-sleep cycles passed, with telemetry still available after deep resume and rising from 5.43 W to 15.34 W under load. [Contributor's exact-head report](https://github.com/aurora-silicon/linux/pull/5085)
