# gpubench #67 J316c M1 Max GPU baselines

The same J316c M1 Max recorded six runs with gpubench suite `ccd294c`.
The exact publication commit `b98ead7fc012e647d23195daf56a3bfb89f661dc`
contains both sets of collected results. These are historical measurements
on the systems listed below.

- macOS 27.2 build 26B123. Two verified runs each had 62 successful rows and
  20 skips. The extra multi-queue run had 20 successful rows with output
  verification disabled. The separate ray-tracing probe completed six rows.
- Aurora Fedora 44 kernel 7.3.0-53 with Mesa `932669a`. Two verified runs
  each had 70 successful rows and 12 skips. The kernel predates Linux #4509
  and #4582.

The pinned macOS record SHA-256 is
`7486aed3af9c5e7a4827189d96d733c0ae6da552e703d9aa53f06065670bda79`.
Readback with the device-specific gate accepted the pinned reference and
evaluated the baseline as blocked. The report counted 15 wins among 62
comparable reference targets, 20 noncomparable reference skips and five
record eligibility checks that the historical Linux baseline did not meet.

[Exact publication commit and original run details](https://github.com/aurora-silicon/gpubench/pull/67).
