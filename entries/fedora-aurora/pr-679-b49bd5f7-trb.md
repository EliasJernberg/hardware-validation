# aurora-silicon/fedora-aurora#679 (`b49bd5f73f75`) — 2-Family Exact-Head Native ARM64 Verification

- **PR**: `aurora-silicon/fedora-aurora#679` (`Reload systemd before %posttrans starts a packaged unit (update-aura, mesa-aurora-fex-guest)`)
- **Tested head**: `b49bd5f73f75` (archive sha256 `cdd64301d7b544503a6300949dc96e0ad7fdba1df9476a0e2b1e10d7070693dc`)
- **Date**: 2026-12-08 (`2026-12-07T20:50Z`)
- **Result**: **PASS**
  - `J700` (MacBook Neo, `T8140`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): native `rpmspec -q` parsed `update-aura-20261124-8.fc45.aurora` and `mesa-aurora-fex-guest-26.3.0-42.fc45.aurora`; verified `systemctl daemon-reload || :` precedes `start` in `%posttrans` of both specs and `#656`'s `-7` changelog is preserved; `SELinux=Enforcing`, `FAILED_UNITS=0`, read-only, zero reboot.
  - `J616s` (M4 Pro 16", `T6040`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): identical native `rpmspec -q` and `%posttrans` ordering checks PASS; `SELinux=Enforcing`, `FAILED_UNITS=0`, read-only, zero reboot.
