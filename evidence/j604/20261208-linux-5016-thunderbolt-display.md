# Linux #5016 Thunderbolt display on J604

Contributor-reported on a 14-inch M4 MacBook Pro (J604) at 5b4d3e9fe25b3724035133fcf3187ca10b51c92a, kernel 7.3.0-1-900-ARCH, Aura 1.0.0b19 and firmware 26.6.2. The contributor rebuilt the committed J604 DTB and reported it was byte-identical to the tested DTB.

Apple Studio Display negotiated 20.0 Gb/s ×2 and displayed 5120×2880 at 60 Hz on all three ports. USB hubs enumerated and hot replug restored the display. The SoC-off resume counter advanced from 0 to 3. The attached-display sleep tests used the right port. The first display enable after wake failed with -67, and the picture returned roughly six seconds later through hotplug. The sole failed systemd unit was also failed on the baseline. Other Thunderbolt peripherals, left-port display deep sleep and s2idle were outside this run.

[Contributor hardware report](https://github.com/aurora-silicon/linux/pull/5016)
