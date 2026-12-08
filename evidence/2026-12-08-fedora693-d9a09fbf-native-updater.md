# Fedora Aurora #693 updater tests on J473 and J616s

GX-ROWS ran the Stage 2 updater fixtures from
`d9a09fbf271811db617b8888162abfe2275b0825` on J473 (T8112) and J616s
(T6040), using Fedora 45 ARM64, Python 3.15.2 and the same saved EDGE kernel
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`.

The shell syntax, Python compilation and `--retry` option checks passed
on both machines. The updater suite ran 179 tests with zero failures or
skips on each, using the installed `dtc`.

These were native userspace fixture runs. The operator did not alter the
live Stage 2 installation or boot a Stage 2 trial from this revision.

[Exact-head native test report](https://github.com/aurora-silicon/fedora-aurora/pull/693#issuecomment-7510351551)
