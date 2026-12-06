# Linux #4646 zero-duty PWM on j613

The hardware report pins Linux `6a2fbb31307244630d0733b1c536953dd844c034`. Direct and repeated full-to-zero transitions preserved enabled-zero readback while runtime suspended. The raw PWM enable/disable sequence passed, and both s2idle and deep resume retained zero brightness and allowed normal recovery.

[Exact hardware result](https://github.com/aurora-silicon/linux/pull/4646#issuecomment-7449446780)
