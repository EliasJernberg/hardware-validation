# ALARM #572 manual hibernation trial on J815

The draft reports a J815 trial using package files from `999759b75734ca29eddbcba917c4a9c46a9423e9` installed by hand, kernel Linux #4187 at `e63e26effc14`, and aura #660 with hibernation enabled. With HibernateMode set to reboot, the machine wrote an image and restored it after cold boot in 42 seconds. The reporter verified speaker protection on the same interface, preserved charge limit, Wi-Fi, Bluetooth, GPU and internal display. No failed units were reported after resume.

Image installation, the distribution initramfs and boot configuration refresh, default shutdown mode, and J813 remain outside this trial.

[Contributor trial](https://github.com/aurora-silicon/alarm-aurora/pull/572)
