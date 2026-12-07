# Linux #5068 on J293

The contributor reported testing `7cfc356112c77528c9be19bf32b73050ba80e78f` on J293 (M1 MacBook Pro 13-inch) with OS and system firmware 27.2. The live DT contained the five PHY test triples. Three consecutive suspend-to-RAM cycles on battery succeeded without a reboot. Each logged D-PHY resume and DCS frame transfer after display pipe power loss.

The `tiny-dfr` service restarted and redrew the Touch Bar in 266 ms. The contributor reported zero flip-completion or vblank timeouts, no failed units and no new kernel errors. Aura version was unreported.

[Contributor's exact-head hardware report](https://github.com/aurora-silicon/linux/pull/5068)
