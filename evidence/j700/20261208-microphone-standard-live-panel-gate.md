# J700 built-in microphone standard and low-power capture gate

MIC-STANDARD ran a guarded one-shot on the MacBook Neo (J700, T8140)
using the `2ab8cd5a9c4f90427b4824dc79a38a6eaf381a7d` kernel kit and its
matched J700 DTB. The kit's modules archive and J700 DTB matched their
manifest. Relative to that kit source, Linux #5132 head
`e5f2f7576e9f4870f0a2bd8118793fa4c6ff5be2` changes comments in the
low-power capture driver, documentation and two T6050 DT files. The
J700 runtime code and DT inputs are equivalent for this trial.

The runtime userspace used Speakerguardd #367 `2cd6b6c0`, ALSA UCM #45
`f7ad8fb8`, and Asahi Audio #62 `32827f35` from the kit's heads list.
The kernel exposed `AppleJ700Mic` with the main array at device 0 and
the low-power PCM at device 1. PipeWire exposed exactly one built-in
source, the main array, as the default. The low-power PCM captured
with the display on and its indicator active. With the display off,
ALSA refused capture with `EPERM`. The tester recorded 14 of 14 checks
passing and verified the saved kernel and Stage 2 before and after the
trial.

The kit lists Aurora Diag source `e385859d5d50ff5e166a09e3a05ac9d80b0c90a3`.
The `micstandard.py` implementation, command entry point, package
initializer, and focused test file have the same Git blobs at the
reviewed Aurora Diag #38 head `3965b2eaaee49c697a4ac90887aa8e5c98f39b29`.
The live J700 result applies to that microphone check. The separate
K114s run tests the full exact Diag tree and the read-only command on
the saved kernel.

[Linux source comparison](https://github.com/aurora-silicon/linux/compare/2ab8cd5a9c4f90427b4824dc79a38a6eaf381a7d...e5f2f7576e9f4870f0a2bd8118793fa4c6ff5be2)

[J700 live result and Aurora Diag source context](https://github.com/aurora-silicon/aurora-diag/pull/38)

[K114s exact Diag test result](https://github.com/aurora-silicon/aurora-diag/pull/38#issuecomment-7515298377)
