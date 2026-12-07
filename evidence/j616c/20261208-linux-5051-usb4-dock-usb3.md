# Linux #5051 USB3 through a USB4 dock on J616c

The contributor tested exact head `7becfcc231ae7ddaf07fc08078c7611003c09b4e` on J616c (M4 Max, T6041) with a matched DTB and an Anker Prime Thunderbolt 5 dock. The right port enumerated the dock's SuperSpeed hubs at 10 Gb/s and brought up the card reader, 2.5 Gb/s Ethernet, and 4K display.

On unplug and replug, the USB3 path returned to the PHY before router teardown and reconnected through the dock within seven seconds. The right-port dock retained SuperSpeed devices and Ethernet after s2idle. The left front port also enumerated the SuperSpeed devices and brought up Ethernet.

The contributor reported zero new kernel errors or failed systemd units. The run covers one dock on J616c. Deep sleep, hibernation, T6040, the left rear port, and a second downstream dock were outside this run.

[Contributor’s exact-head test report](https://github.com/aurora-silicon/linux/pull/5051)
