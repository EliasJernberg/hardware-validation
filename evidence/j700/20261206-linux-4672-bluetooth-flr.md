# Linux #4672 Bluetooth function reset on J700

The contributor reports a MacBook Neo J700 (Mac17,5) running Linux 7.3.0-7 with the patched Bluetooth module. Probe recovered the stale state left by unloading the stock module. The patched module passed five unbind/bind cycles, two reload cycles, a coordinated radio restart, two deep-sleep cycles and a reboot. The contributor reported live Bluetooth scanning, Wi-Fi recovery and zero AER errors.

Scope is the contributor's patched-module run. The report gives the running kernel release and module test procedure. It leaves the tested module commit and exact-head full-kernel qualification unconfirmed.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/4672)
