# Linux #5021 replacement DCP deep sleep on J313

The contributor retested 8b526f3b1f5ff7e6f5c2827f08cd90db1c9a3e01 on a J313 M1 Air with 13.5 OS firmware and 27.2 system firmware. Both DCPs restarted after the devices-only rehearsal and after one eight-second RTC-woken deep sleep. After wake, the internal panel and Hyprland rendering worked, with zero DCP, DART or RTKit errors reported. The deep sleep used apple-sep keystore_only=1. No external monitor was attached.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/5021)
