# J773g EDAC wake-event regression

On J773g, the contributor reports at least four spurious EDAC uncorrectable-error messages within eight seconds of waking from SoC-off deep sleep with the unpatched DTB. With the DTB at Linux `a64cffb3c0966d9f7a67f46ddd3590dabb708964`, two consecutive deep-sleep cycles succeeded and neither produced an EDAC uncorrectable-error message. Debug logging showed the wake-latched source was recognized, DisplayPort stayed connected and enabled, and zero systemd units failed.

The contributor reports six T8132 DTBs built without DTC warnings. Native wake coverage here is on J773g.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5064)
