# Aurora Diag #32 native root and non-root tests on J473 and J616s

GX-ROWS ran Python 3.15.2 tests on native ARM64 at exact source
`e2715b86592b750f44d376cdbcee6f6c93d2a9d4`, with Linux
`7.3.0-669c36d9743b-47910677095.1-aurora-edge` on both Macs.

J473 (T8112) passed all 217 tests as a non-root user in 22.220 seconds
and as root in 23.186 seconds. J616s (T6040) passed all 217 as root in
23.493 seconds. The `test_root_only` case passed in each run, covering
both caller modes. Python compilation passed on both Macs. The tests
ran without changing either host's installed configuration.

[Exact-head native test receipt](https://github.com/aurora-silicon/aurora-diag/pull/32#issuecomment-7511378369)
