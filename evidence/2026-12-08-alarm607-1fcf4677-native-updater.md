# ALARM Aurora #607 updater fixture tests on J473 and J615

GX-ROWS ran the updater fixtures at
`1fcf46776cf83b29bc9d359ad74040d3d8d01d5b` on J473 (T8112) and J615
(T8122), using Python 3.15.2 and the installed `dtc` on saved EDGE
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`.

Bash syntax and Python compilation passed on both machines. Each
machine passed 179 bootchain tests, 28 Arch bootchain tests and 42
updater tests, with zero failures or skips. The runs were read-only
userspace fixture checks. No live Stage 2 flash or trial boot ran.

[Exact-head native test report](https://github.com/aurora-silicon/alarm-aurora/pull/607#issuecomment-7510548604)
