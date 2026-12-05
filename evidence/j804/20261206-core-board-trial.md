# J804 core board trial

The Linux #4372 author reports that an earlier J804 DTB from
`e99a41a6de1ae538b25202828b789d0fbe5fd0d7`, with the companion NVMe/USB DTS
commit for disk root, booted a Fedora Aurora kernel on the M6 MacBook Pro.
All 12 CPU cores came online, the watchdog device appeared, and the keyboard
backlight responded to manual changes and was visibly lit. SMC hardware
monitoring exposed temperatures, fan speed, power, voltage, and current.
The system reached GNOME Initial Setup on simple-framebuffer with zero failed
systemd units.

The merged PR head `46bdb0016c25bb095a4f6ef72eb4732b3cc1603b` moves shared
nodes into the T8152 include. The author validated the binding and compiled
DTBs after the move. The native measurements above came from the earlier
board DTB and disk-root stack.

[Author's J804 core board report](https://github.com/aurora-silicon/linux/pull/4372)
