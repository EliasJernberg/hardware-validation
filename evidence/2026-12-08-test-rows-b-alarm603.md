# alarm-aurora#603 exact-head 3-Mac native aarch64 verification (J700 A18 Pro + J713 M4 + J616s M4 Pro)

- **PR:** https://github.com/aurora-silicon/alarm-aurora/pull/603
- **Exact head:** `1a2fb3fb8711342e9510de9274e04a791575d081` (archive sha256 `208fbd7b5fa275cf08ec72b04144b20e0be08d364886419b8e084ef447879c33`)
- **PR receipt:** https://github.com/aurora-silicon/alarm-aurora/pull/603#issuecomment-7491544659
- **Saved kernel:** `7.3.0-84734bd09c79-47817180667.1-aurora-edge` (read-only, zero reboot, SELinux `Enforcing`, 0 failed units)

| Board | SoC | Boot ID | PKGBUILD + `test_pkg_provenance` | Live `renderD128` driver | Fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `j700` | `T8140` (A18 Pro) | `6a2de850-3bf8-4423-83d7-9d38de3dc46b` | PASS (`8/8 OK`) | `aurora` | 0 | PASS (recipe scope) |
| `j713` | `T8132` (M4) | `ef89c7f4-2c7c-45e0-bee2-a66eabc0f6ce` | PASS (`8/8 OK`) | `aurora-g16` | 0 | PASS (recipe scope) |
| `j616s` | `T6040` (M4 Pro) | `bf767ee9-113d-46b9-835a-bc1fe4238d11` | PASS (`8/8 OK`) | `aurora` | 0 | PASS (recipe scope) |
