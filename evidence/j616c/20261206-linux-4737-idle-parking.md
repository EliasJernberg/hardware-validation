# Linux #4737 J616c idle cluster parking

The contributor reports more than 1,000 idle cluster parks on J616c (M4 Max, T6041) with zero transition failures, three successful suspend-to-idle cycles and three successful deep sleep cycles. They also report no regression under sustained load. The receipt appears in the description of the single-commit PR at `57c8996775bc0497ace893bf9c66b3f72de1321b`. The report supplies the target and counts and leaves the running kernel build identifier unspecified.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/4737)
