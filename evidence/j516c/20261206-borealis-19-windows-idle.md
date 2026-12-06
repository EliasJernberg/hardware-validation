# Borealis #19 Windows processor idle on J516c

The author reports a Windows Boot 50 trial on J516c (Mac15,9, T6031 M3 Max), using the Windows processor extension driver under the paired Aura hypervisor change. Windows reported two idle states, more than 716,000 aggregate idle executions and zero idle failures. The author also reported that all devices were healthy and that Geekbench single-core and multi-core scores rose from 2,082 and 19,606 to 2,365 and 20,728.

The PR head was `6d0e5ce58ef29bfa3a967aa4be3d296ac168e654` when recorded. The test narrative gives the boot number and links the paired work. It leaves the booted driver and hypervisor artifact hashes unspecified.

[Contributor's Windows test report](https://github.com/aurora-silicon/Borealis/pull/19)

[Paired Aura source change](https://github.com/aurora-silicon/aura/pull/698)
