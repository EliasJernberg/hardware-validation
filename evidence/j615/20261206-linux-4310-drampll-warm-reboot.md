# Linux #4310 DRAMPLL warm-reboot soak on J615

The contributor reports three consecutive successful warm reboots on a J615 M3 MacBook Air with the EG02 TB5 enclosure and GeForce GTX 1080. The tested #4310 revision was `108cfc31256df8b1eb8c3fdfaa1a8018d9aa8660`, paired with Linux #3519 at `5b6ee8bd24e9` and #4015 at `0c288427de5c`. The run reached 3337 MHz with training and PLL status healthy. Each boot matched all six 16 MiB VRAM checksums. The report records zero oops, warnings, DART faults, FIFO faults or scheduler errors and a clean return to the saved Edge kernel.

This row covers the reported combined build. Qualification of current #4310 head `39e57d39a0d03a544ebc480adcd0af38ccb92755` remains open.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/4310)
