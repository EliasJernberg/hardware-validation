# Native CEC package patch checks across four distributions

GX-ROWS exercised the shared mixed-adapter patch against Aurora CEC pin `3d59ce931228` on native Fedora 45 aarch64. The ported patch applied cleanly and all 23 focused CEC tests passed on both machines for each package. These receipts cover package validation and the test suite. Tainted evidence: no.

| Packaging PR | Exact head | Native hosts | Additional result |
| --- | --- | --- | --- |
| [Fedora #682](https://github.com/aurora-silicon/fedora-aurora/pull/682#issuecomment-7523003596) | `ce4d3c1948f06a1ec19a46b31359d7fef09e5981` | J473, J615 | 78/78 spec tests |
| [NixOS #472](https://github.com/aurora-silicon/nixos-aurora/pull/472#issuecomment-7523004278) | `a373eb65811715aaf2adbb3e44a6aa035d5a6f99` | J473, J615 | Source SHA-256 matched |
| [Debian #71](https://github.com/aurora-silicon/debian-aurora/pull/71#issuecomment-7523073123) | `54c9f4d3fce819a6f3803443bb9f00e3d5c4656d` | J473, J700 | 144 tests ran, 17 skipped |
| [ALARM #601](https://github.com/aurora-silicon/alarm-aurora/pull/601#issuecomment-7523073797) | `03f6f2c1a46260cc34b2668f9d74bee7fc5facd9` | J473, J700 | 1,070 tests ran on J473 with four skips; 52 targeted tests ran on J700 |
