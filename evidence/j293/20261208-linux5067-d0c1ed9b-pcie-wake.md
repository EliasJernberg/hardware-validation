# Linux #5067 J293 PCIe wake and Wi-Fi suspend validation

The contributor tested Linux `d0c1ed9bbc13a6f5413fe7e2f9a7fe845115a8f6` on J293 with BCM4378 and OS and system firmware 27.2. One s2idle cycle and three consecutive firmware-assisted deep-sleep cycles on battery succeeded within the same boot. [Contributor results](https://github.com/aurora-silicon/linux/pull/5067)

Wi-Fi endpoint wake remained enabled in all five recorded samples. The contributor observed zero spurious PME interrupts, zero Wi-Fi/Bluetooth bounce events, zero failed units and zero new kernel errors. Hardware verification of SMC-relayed WoWLAN on M2 through M4 remains open.
