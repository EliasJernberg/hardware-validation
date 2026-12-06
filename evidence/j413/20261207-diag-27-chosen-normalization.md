# J413 diagnostics chosen-property normalization

The [J413 report](https://github.com/aurora-silicon/aurora-diag/pull/27#issuecomment-7460693536)
identifies aurora-diag #27 head 39d5eb9289717e1c5521ba4b3f4a5d9063efec11
on Linux 7.3.0. Native arm64 pytest passed 176 tests with two skips.
Reading the live chosen node mapped legacy firmware properties to
their canonical keys without retaining any legacy keys in the result.
