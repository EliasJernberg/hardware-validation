# J700 Fedora #686 JPEG decoder ranking

The contributor ran a stock-versus-patched A/B on J700 (T8140) with two Apple JPEG decoder engines and kernel `7.3.0+`. The patched plugin was built from `465e5c0c2a6380d2234264dc789fd3486f51e0af`. Its SHA-256 is `ceb00da0d06050c3ce61d298068b7044cf0d303525f41e4d9947a91295ad0504`. [Contributor results](https://github.com/aurora-silicon/fedora-aurora/pull/686)

Both V4L2 JPEG decoder factories moved from rank 257 to rank 128, below software `jpegdec` at 256. Under both `decodebin` and `decodebin3`, grayscale baseline, progressive 4:2:0 and 2×2-sampled 4:2:2 moved from fail to pass. The other three sampled images continued to pass and explicit use of each hardware decoder stayed working. The contributor reported no Apple JPEG errors or SELinux denials, with SELinux enforcing and zero failed units.

The renamed decoder patch has the same Git blob `e8480413a0e6aecf941254f1ed4f40cb783a8096` at packaging head `c48da23050451c23729d7026b0ad676e06d75c4e`. That head also incorporates a separate encoder patch and changes the RPM release. The A/B used the earlier plugin binary. [Packaging revision](https://github.com/aurora-silicon/fedora-aurora/pull/686#issuecomment-7492124610)
