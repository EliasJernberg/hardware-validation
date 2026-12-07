# J700 Firefox hardware-encode component probes

For Fedora #688 revision `59d7c6f75676d89c38c7f84fe4c3a692f73d2dfc`, the contributor reports that an extracted encoder probe on J700 found H.264 and HEVC V4L2 M2M encoders and did not claim VP8. With the intended Firefox context settings, direct libavcodec calls encoded all six frames for each codec, including a forced IDR. The report records zero packet durations and an H.264 forced IDR without repeated parameter sets.

This tests the extracted probe and direct codec calls on the saved Fedora kernel. A PR-built Firefox RPM and end-to-end WebCodecs execution remain outside the reported tests.

[Contributor report](https://github.com/aurora-silicon/fedora-aurora/pull/688)
