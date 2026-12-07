# Vane #60 cross-task register carry-over

The contributor reports that the S-06 matrix matched byte for byte on both tested systems. The matrix included 14 compiled multi-task programs and two stripped-register probes. The contributor reported clean kernel logs on both systems.

| System | Kernel | Result |
| --- | --- | --- |
| M4 Air (H16) | 7.3.0-air-m4-dc7718206cdb | 16/16 byte-identical |
| M5 Air (H17) | 7.3.0-air-m5-eb6d9ec180e8 | 16/16 byte-identical |

Vane e081c70f0de92d8a43e08ec60b8c55a44c8c131f records these observations in its evidence ledger and leaves the executable model unchanged.

[Contributor report](https://github.com/aurora-silicon/vane/pull/60)
