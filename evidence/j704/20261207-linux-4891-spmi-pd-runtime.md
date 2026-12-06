# J704 Linux #4891 SPMI and USB-C power delivery runtime trial

The [contributor](https://github.com/aurora-silicon/linux/pull/4891) reports the DT changes from Linux #4891 head `e1b3b56c5e30ac1068e08e87e0131192932e87fd` in the installed J704 DTB reported as `7113166b…`, running `7.3.0-1-56-ARCH` with the default kernel command line.

All nine edge interrupts registered and fired in the hot-plug and charging trials. All three tested USB-C power-delivery controllers entered runtime suspend when idle. USB-C and MagSafe charging, battery operation, USB-C hot-plug, and DisplayPort replug passed. The reporter observed zero runtime SPMI faults, zero new power-delivery driver errors and zero new failed units.

The trial covers the matching DT changes on J704. System suspend and the pending MagSafe controller interrupt wiring were outside the test.
