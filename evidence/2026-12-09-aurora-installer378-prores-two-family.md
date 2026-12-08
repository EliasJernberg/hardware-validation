# Aurora Installer #378 native ProRes extractor tests

J713 (T8132) and J700 (T8140) ran exact source
`3d78d70aa2d1cb606c8977c31e7d29c4a478a7a8` on native ARM64 Fedora 45
with Python 3.15.2. Both compiled the Python extractor and its test
module and passed 20/20 focused ProRes tests. Each full suite ran 504
tests with 18 skips and zero failures.

These rows cover the Python extractor and Linux test suite. The PR
tracks Swift/macOS separately in CI.

[Two-family native verification](https://github.com/aurora-silicon/aurora-installer/pull/378#issuecomment-7521880320)
