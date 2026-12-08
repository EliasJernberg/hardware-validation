# APFS xfstests harness verification on J473 and J700

Both Macs ran Fedora 45 aarch64 with GNU Bash 5.3.15 and Linux `669c36d9743b`. Each native test used the exact source archive and passed Bash syntax checking. The trials used fixtures and stubs without rebooting or touching real block devices.

| PR and head | J473 (T8112) | J700 (T8140) | Scope |
| --- | --- | --- | --- |
| [APFS #92](https://github.com/aurora-silicon/apfs/pull/92#issuecomment-7528040365), `9b2632db12c87338ccc0bf1d19407a0088d1d6f4` | 10/10 pass | 10/10 pass | Synthetic sysfs stacked device-mapper topology, depth bounds and unsafe target rejection |
| [APFS #93](https://github.com/aurora-silicon/apfs/pull/93#issuecomment-7528041293), `f7aef8a5f1678887a0c8ff34b252267929e581e8` | 3/3 pass | 3/3 pass | Generated mkfs wrapper argument filtering, distinct UUIDs and unsafe target refusal |

The receipts cover the harness scripts. They do not measure filesystem runtime behavior.
