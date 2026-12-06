# Linux 4855 J516s RTKit and s2idle

The [J516s report](https://github.com/aurora-silicon/linux/pull/4855#issuecomment-7460422639)
identifies Linux #4855 head 13517c731027bdac2cc1bcedd79c0980c89f473e
in trial kernel 7.3.0-j516s-m3pass on main 077c55759e5c.
All enumerated RTKit clients initialized. A guarded s2idle cycle
resumed on the same boot with clean NVMe re-init and restored display.
No RTKit crashes, timeouts or warnings were reported. On-target
RTKit and crashlog KUnit passed 46/46. Host retained-session and
OSLog suites passed, including the PWRGATE acknowledgment and wake fixture.
