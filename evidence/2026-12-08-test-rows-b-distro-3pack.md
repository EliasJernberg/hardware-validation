# Native aarch64 2-family verification: alarm-aurora#585, fedora-aurora#675, fedora-aurora#665 (J713 M4 + J700 A18 Pro)

- **Saved kernel:** `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (read-only, zero reboot, SELinux `Enforcing`, 0 failed units)
- **Hosts:** `j713` (`T8132`, `boot_id=66abb8af-2ecc-4069-8c8f-2d70ab7fa536`), `j700` (`T8140`, `boot_id=bb1748ac-1149-42ba-92f1-9b5a0d6f7cd5`)

| PR | Exact head | Archive SHA-256 | Checks run natively on J713 + J700 | Receipt | Result |
| --- | --- | --- | --- | --- | --- |
| `aurora-silicon/alarm-aurora#585` | `dd49361c90903670400199b71c5033901ab778ca` | `35940b8a6e1c7c1b0913b1e130fe2a66490c05701a5782b653acfb05ff4b1763` | `bash -n` (8 files) + `py_compile` (3 files) + 7 unittest modules (`170 OK, skipped=3`), `DMESG_FAULT_DELTA=0` | https://github.com/aurora-silicon/alarm-aurora/pull/585#issuecomment-7487053922 | PASS |
| `aurora-silicon/fedora-aurora#675` | `d10eafe847a28de0103094a95600e7719753f7ed` | `216791e7be332d943b8cdbe23b6fd294f2ff86269de873b3845d90618638e7d2` | `test_v4l_utils.py` (`2/2 OK`) + `rpmspec --parse` (J700), `DMESG_FAULT_DELTA=0` (recipe scope) | https://github.com/aurora-silicon/fedora-aurora/pull/675#issuecomment-7487054815 | PASS |
| `aurora-silicon/fedora-aurora#665` | `913f9ae5c874aa1e7ebddf89acb9ddb40575a7d6` | `a80465bb7b0dee5146b74c4dda0e639b2f7a7766a959cb9cc8db408d3c49e2f0` | `test_prores_v4l2.py` (`3 tests, OK skipped=1`) + `rpmspec --parse` (J700), `DMESG_FAULT_DELTA=0` (recipe scope) | https://github.com/aurora-silicon/fedora-aurora/pull/665#issuecomment-7487055712 | PASS |
