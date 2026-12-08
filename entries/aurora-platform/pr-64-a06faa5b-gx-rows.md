# Aurora Platform #64 native CEC regression tests

- PR https://github.com/aurora-silicon/aurora-platform/pull/64
- Exact head `a06faa5b433f96859609558617fd0a307dc27c2e`, source tarball SHA-256 prefix `e2742b7c1eb8`.
- GX-ROWS tested 2026-12-09 AEDT on native Fedora 45 `aarch64`, Python 3.15.2, kernel `7.3.0-669c36d9743b-47910677095.1-aurora-edge` on both hosts. No reboot.
- Tainted evidence: no.

| Mac | SoC | Shell syntax and Python compilation | CEC tests | Full unit suite |
| --- | --- | --- | --- | --- |
| J473, Mac mini M2 | T8112 | Pass | 23/23 pass | 361 ran, 26 skipped, zero failures |
| J615, MacBook Air 15-inch M3 | T8122 | Pass | 23/23 pass | 361 ran, 27 skipped, nine errors from missing `make` |

The native tests ran the CEC test cases on both machines. The receipt does not claim a physical HDMI-CEC link test.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/aurora-platform/pull/64#issuecomment-7522232551)
