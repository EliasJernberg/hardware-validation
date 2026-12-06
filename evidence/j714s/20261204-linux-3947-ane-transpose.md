# J714s ANE transpose validation

The [Linux #3947 author](https://github.com/aurora-silicon/linux/pull/3947)
reports that `aa4197e4deb3` was included in combined Boot #11
`e7ab6d7b65c2` with other PR heads and local patches. Two ANE
matmuls achieved relative L2 errors of 3.673e-04 and 5.011e-04 against
float64, with no non-finite results. MobileNet classified 4/4 in each
of three runs, with medians 2.505, 2.529 and 2.507 ms. The report
records zero ANE warnings and recoveries. M4 interleave-8 runtime
qualification remains outstanding.
