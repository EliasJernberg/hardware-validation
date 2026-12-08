# Fedora and NixOS updater tests on J473 and J615

ASAHI-PURGE reports read-only native aarch64 checks on J473 (T8112) and J615 (T8122), both running Linux `669c36d9743b`. SELinux was enforcing and both Macs had zero failed units before and after each run.

| PR and exact head | J473 | J615 |
| --- | --- | --- |
| [Fedora #699](https://github.com/aurora-silicon/fedora-aurora/pull/699), `b3d3405ec01f4ff21e39c19705651cf445bbbd4b` | Bash syntax passed, 128/128 updater and spec tests | Bash syntax passed, 128/128 updater and spec tests |
| [NixOS #478](https://github.com/aurora-silicon/nixos-aurora/pull/478), `f2051c4d166c32fa0daef93a979513981ad50703` | 2/2 provenance checks and 181/181 vendored tests | 2/2 provenance checks and 181/181 vendored tests |

These runs exercised the local test suites. The separate NixOS fallback replay found an unusable retry instruction. [Exact NixOS review](https://github.com/aurora-silicon/nixos-aurora/pull/478#pullrequestreview-6247621029)
