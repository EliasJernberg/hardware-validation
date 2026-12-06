# Linux #4646 zero-duty PWM on j516s

The hardware report pins Linux `6a2fbb31307244630d0733b1c536953dd844c034`. Five direct full-to-zero transitions cleared PWM CTRL, and five runtime resume readbacks restored zero CTRL. The candidate preserved enabled-zero readback and passed one s2idle cycle and nonzero recovery. This row measured the controller registers; direct optical confirmation was unavailable.

[Exact hardware result](https://github.com/aurora-silicon/linux/pull/4646#issuecomment-7449422952)
