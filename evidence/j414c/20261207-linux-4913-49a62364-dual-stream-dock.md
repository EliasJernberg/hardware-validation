# J414c Linux #4913 dual-stream dock

The [contributor's report](https://github.com/aurora-silicon/linux/pull/4913) identifies Linux `49a6236485e43e25f6585afbf3a4bebcdc8d5e8a` on the 14-inch J414c M2 Max MacBook Pro running Hyprland. The laptop booted with the dock attached.

The internal 3024×1964 panel, Dell 3840×1600 display and LG 3840×2160 display were all active at approximately 60 Hz. The LG was usable in portrait. The saved `912462bb` baseline showed the internal and Dell displays active with the LG connector disconnected.

This trial covers docked boot and mode readback in Hyprland. Docked suspend/resume, hot-unplug/replug and other Mac or compositor configurations remain untested in this report.
