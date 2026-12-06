# Linux #4672 Bluetooth function reset on J700

The contributor reports a MacBook Neo J700 (Mac17,5) running Linux 7.3.0-7 with the patched Bluetooth module. Probe recovered the stale state left by unloading the stock module. The patched module passed five unbind/bind cycles, two reload cycles, a coordinated radio restart, two deep-sleep cycles and a reboot. The contributor reported live Bluetooth scanning, Wi-Fi recovery and zero AER errors.

The contributor's updated Tested line explicitly pins the patched module to PR head `101b32b6756a5901cbc672a72cc4f5112a2b7191`. The enclosing kernel remains Linux 7.3.0-7. This row covers the exact Bluetooth driver change loaded as a module, including the full radio restart and post-recovery sleep.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/4672)
