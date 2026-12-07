# J713 EDAC wake-latched property and s2idle

The contributor reports a guarded J713 trial using the DTB built at Linux `a64cffb3c0966d9f7a67f46ddd3590dabb708964` and the saved production kernel. The EDAC driver source matches the PR head. The live event-log node exposed wake-latched source 0 and monitored 12 sources.

A 12-second RTC1 s2idle wake passed. All 12 event-log IRQ counters stayed at zero before and after the wake. The report records no IRQ storm or oops, no failed units, SELinux Enforcing, and a verified return to the saved production boot. This row covers s2idle. The separate J773g result covers SoC-off deep sleep.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5064#issuecomment-7494022017)
