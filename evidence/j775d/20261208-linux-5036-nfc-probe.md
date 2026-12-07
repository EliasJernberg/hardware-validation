# Linux #5036 J775D NFC probe and park

The contributor reports a matched J775D (M5 Ultra) A/B in window `nfcro3@20261207-0120`. Both arms carried Linux #3989 for boot. The candidate DTS patch matches PR head `e36be5808c6950712c2cde1c41a6908fc2c4c269` by patch ID after a message-only amend. Candidate build `66da2d5d6f2fcc97` and baseline build `40dbe88caa6f885c` ran on a read-only root.

Baseline left the NFC controller unbound. The candidate identified NCI 1.0 and parked the controller with VEN low at boot, after module reload, and after a matched 10-second s2idle followed by reload. Both arms exposed Wi-Fi and Bluetooth interfaces and reported zero new kernel errors or failed services relative to baseline. Live Wi-Fi association and firmware-mediated sleep were outside the test.

[Contributor A/B and build provenance](https://github.com/aurora-silicon/linux/pull/5036)
