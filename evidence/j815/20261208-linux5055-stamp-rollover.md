# J815 GPU completion rollover

The contributor reports that render and compute completed through 24-bit stamp rollover with zero GPU errors using a shifted-stamp test build. The reported sequence crosses from `0xffffff00` to `0x00000000`. The report names the test offset but gives no test-build commit. This is instrumented rollover evidence associated with Linux #5055, with exact unmodified-head qualification unverified.

[Contributor result](https://github.com/aurora-silicon/linux/pull/5055)
