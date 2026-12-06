# J516s PMP fast-die-effort wiring

The [Linux #4883 author](https://github.com/aurora-silicon/linux/pull/4883)
reports testing head ae25054a067faea8ea04bb5b4a3e321f6a960981
on J516s with kernel 7.3.0-m3parity+ and the PMP link enabled.
The live DT linked both clusters to the running PMP report provider
with separate lanes. Both clusters exited fallback and reached
their full maximum frequencies without cpufreq warnings or errors.
The reported UML display-gate KUnit and PMP supplier controls passed.
