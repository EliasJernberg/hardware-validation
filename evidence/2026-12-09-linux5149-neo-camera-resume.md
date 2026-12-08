# Linux #5149 J700 camera and suspend regression

The J700 trial merged exact `e6831c7639db4af420bb847a0925330b9ec2ce1c`
onto main `23ff117bff67`. The reporter verified all 12 changed blobs
byte-identical to the PR head. The instrumented boot ran with SELinux
enforcing and the Apple KUnit suites enabled.

The live camera returned 20/20 frames before suspend and 10/10 after
an eight-second RTC wake. The suspend success count increased by one,
with zero failures and zero warnings. Native KUnit passed 74 tests
across ISP camera, DAPF, hardware, shared allocation and V4L2. All 37
camera suite cases passed, including refusal when the required indicator
is unavailable.

[J700 receipt](https://github.com/aurora-silicon/linux/pull/5149#issuecomment-7519490746)
