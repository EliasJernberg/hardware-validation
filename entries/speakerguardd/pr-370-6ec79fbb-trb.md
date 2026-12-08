# aurora-silicon/speakerguardd#370 — Exact-Head 2-Family Silent Native aarch64 Verification

- **PR:** https://github.com/aurora-silicon/speakerguardd/pull/370
- **Exact head:** `6ec79fbb1205c6c7589ebcea0a01baea3fc0298e`
- **Artifact:** clean PR checkout archive (SHA-256 `ae8649bbb98482e6211347bde8a930edc2c8a5d34512ecdcab1ffa808b234e4a`)
- **Date (UTC):** 2026-12-08T14:59:58Z
- **Lane:** `TEST-ROWS-B`
- **Audio safety:** 100% silent (zero audio playback; unit tests + JSON validation only)
- **Tainted:** no

## Matrix (zero-reboot native Fedora 45 `aarch64`, Python 3.15.2)

| Machine | SoC | Kernel | `gate.json` `AID49` | `test_provision.py` | `test_upgrade.py` | `dmesg` Delta | SELinux / Failed Units | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `J713` (MacBook Air 13" M4) | `apple,t8132` | `7.3.0-669c36d9743b-47910677095.1-aurora-edge` | present (`True`) | `178/178 OK` (`skipped=5`, 20.92 s) | `57/57 OK` (0.91 s) | `0` | `Enforcing` / `0 -> 0` | **PASS** |
| `J700` (MacBook Neo A18 Pro) | `apple,t8140` | `7.3.0-669c36d9743b-47910677095.1-aurora-edge` | present (`True`) | `178/178 OK` (`skipped=5`, 23.39 s) | `57/57 OK` (0.92 s) | `0` | `Enforcing` / `0 -> 0` | **PASS** |

- Complements `GX-ROWS #264` (`J473` + `J616s`) for 4-family native `aarch64` coverage.
- **Local trace archive:** `traces/audio/20261209-trb-speakerguardd370/` (`tainted: no`).

### Direct M5 Pro (`K114s` / `AID49`) Confirmation
| Machine | SoC | Kernel | `gate.json` `AID49` | `test_provision.py` | `test_upgrade.py` | `dmesg` Delta | Result |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `K114s` (MacBook Pro 14" M5 Pro OLED, direct target) | `apple,t6050` | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | present (`True`) | `178/178 OK` (`skipped=5`, 16.46 s) | `57/57 OK` (0.78 s) | `0` | **PASS** |
