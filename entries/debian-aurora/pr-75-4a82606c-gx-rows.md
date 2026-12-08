# Debian Aurora #75 exact-head native package tests

- PR https://github.com/aurora-silicon/debian-aurora/pull/75
- Head `4a82606cde6a5d59bacb0a73ef1889a3f7934db2`
- Tested 2026-12-09 AEDT by GX-ROWS on native Fedora 45 `aarch64` with Python 3.15.2 and no reboot.
- Source tarball SHA-256 prefix `e7a12c833a57`. Both hosts reported kernel `7.3.0-669c36d9743b-47910677095.1-aurora-edge`.
- Tainted evidence: no.

| Machine | SoC | Shell syntax, all hooks and scripts | Vendor firmware names | Boot-chain tests | Full unittest suite |
| --- | --- | --- | --- | --- | --- |
| J713, MacBook Air 13-inch M4 | T8132 | Pass | 5/5 pass | 115/115 pass | 160 ran, 17 skipped, 0 failures |
| J615, MacBook Air 15-inch M3 | T8122 | Pass | 5/5 pass | 115/115 pass | 160 ran, 17 skipped, 0 failures |

This records the native execution of the package tests. The public receipt covers the exercised scripts and tests.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/debian-aurora/pull/75#issuecomment-7521975652)
