# ALARM #353 live device-tree firmware admission checks

DRAFT-USERSPACE tested the CI-built `aurora-firmware-20261018-12` package from exact head `314cf8d90db1636b2f8c257da03d8b2150aa4bc8` on native aarch64 J700 (T8140), J615 (T8122), and J616s (T6040). Package metadata, shell syntax, and the initcpio utility list passed.

The extracted admission script read each live device tree with module loading replaced by echo. On J700 it selected dockchannel HID, AOP and the MT7932 radio modules with the existing firmware present, and deferred AOP and the radio with an empty firmware directory. On J615 and J616s it selected dockchannel HID and AOP and ignored the non-MT7932 radios. No host mutation or reboot occurred. All three reported SELinux enforcing and zero failed services.

[Exact-head package and live-device-tree result](https://github.com/aurora-silicon/alarm-aurora/pull/353#issuecomment-7490747593)
