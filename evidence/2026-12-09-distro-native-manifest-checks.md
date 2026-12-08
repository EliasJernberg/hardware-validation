# Native Debian manifest and NixOS audio packaging checks

GX-ROWS tested these heads on native Fedora 45 aarch64 without reboot or speaker playback. Tainted evidence: no.

- [Debian #78](https://github.com/aurora-silicon/debian-aurora/pull/78#issuecomment-7522808435) at `68e395baf48a99e48487395e0a03bd7ae836d77a`: J473 and J700 passed source and recipe JSON validation. Each full suite ran 161 tests with 17 skipped and no failures.
- [NixOS #481](https://github.com/aurora-silicon/nixos-aurora/pull/481#issuecomment-7522873131) at `feb9dce722568df48ee44b763a113dfa4c019db5`: pinned tarballs and clean application of both audio patches were checked on J473 and J615. The build, install hooks and legacy graph generation were checked on J473, producing 24 speaker PCMs and 77 graph files.
