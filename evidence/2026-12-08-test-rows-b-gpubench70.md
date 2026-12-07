# gpubench#70 exact-head 2-family verification (J713 M4 + J700 A18 Pro)

- **PR:** https://github.com/aurora-silicon/gpubench/pull/70
- **Exact head:** `bf32d7cedba9f96599be84df902eb0fc9238f7f1` (archive sha256 `391af514d9befea38b4d094677c0ab6d67ef7e21beb37eb312dc8daebe7e4861`)
- **PR receipt:** https://github.com/aurora-silicon/gpubench/pull/70#issuecomment-7486793865
- **Saved kernel:** `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (zero reboot, read-only, SELinux `Enforcing`, 0 failed units)

| Board | SoC | Boot ID | Syntax | ENVJ (py+perl) | lib-meta `env_json` | Live kmod | Fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `j713` | `T8132` (M4) | `66abb8af-2ecc-4069-8c8f-2d70ab7fa536` | PASS | PASS (match) | PASS | `aurora` | 0 | PASS |
| `j700` | `T8140` (A18 Pro) | `bb1748ac-1149-42ba-92f1-9b5a0d6f7cd5` | PASS | PASS (match) | PASS | `aurora` | 0 | PASS |
