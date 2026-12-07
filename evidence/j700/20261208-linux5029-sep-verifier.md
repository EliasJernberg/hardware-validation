# J700 SEP bring-up verifier test

The contributor reports that the native aarch64 verifier test passed on J700 at Linux PR #5029 revision `75165152ca2c38c4a1a32d9525f5ad4534ec2c33`, with one test passing in 0.523 seconds, SELinux Enforcing, and zero failed units.

The only source change since `91b5ffb8b153` is three added lines in the Python verifier test. The earlier J700, J615 and J713 boot and suspend results remain attributed to the earlier revision with the same kernel source. The native verifier run used the existing J700 kernel.

[Native verifier result](https://github.com/aurora-silicon/linux/pull/5029#issuecomment-7492875602) · [Prior boot results](https://github.com/aurora-silicon/linux/pull/5029#issuecomment-7488968965)
