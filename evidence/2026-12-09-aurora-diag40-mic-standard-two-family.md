# Aurora Diag #40 native microphone-standard tests

J473 and J713 ran the exact Aurora Diag source
`c292efbb77960f88482e0c32ec866809c41c066d` on Fedora 45 with native ARM64
Python 3.15.2. Both boards passed all 12 focused microphone-standard
cases. The full suite discovered 234 cases on each device and reported
zero failures, with two skips on J473 and seven on J713. This is a native
userspace suite result.

[Two-family receipt](https://github.com/aurora-silicon/aurora-diag/pull/40#issuecomment-7521282535)
