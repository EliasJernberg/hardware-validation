# Linux #5049 J804 peripheral enumeration

The contributor reports testing exact head `dd70bb9353b682428905eadd66abe1835b2d21f4` on J804 (T8152) with system firmware 27.2.1. The SDXC controller enumerated, all three USB4 controllers and 12 aliases appeared, and both external display coprocessors woke and registered their DRM connectors. The associated display DART, ADMAC and ALSA devices bound. The system completed a five-second RTC1 s2idle cycle with one success, zero failures, zero deferred devices and no kernel errors.

The report covers enumeration, bind, cold wake and s2idle. Physical SD card access, USB4 device hotplug, external display modesetting and audio playback remain open.

[Exact-head contributor result](https://github.com/aurora-silicon/linux/pull/5049)
