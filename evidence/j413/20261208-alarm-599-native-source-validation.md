# alarm-aurora #599 initramfs hook source checks on J413

Exact reviewed source head: 92564bcb81820b14206600fac4c6aede0618dd2e. Read-only native source validation without a reboot. The contributor verified pkgrel 18 and that the hook includes /usr/bin/tr, passed bash syntax checks on all three files and verified the isolated-PATH NUL stripping against the running J413 device tree.

[Contributor's exact-head report](https://github.com/aurora-silicon/alarm-aurora/pull/599#issuecomment-7486724917)
