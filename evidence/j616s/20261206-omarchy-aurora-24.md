# J616s (M4 Pro, T6040) — omarchy-aurora #24 Exact-Head PASS

- **Date**: 2026-12-06
- **Host**: MacBook Pro 16" M4 Pro (`apple,j616s`, `apple,t6040`)
- **OS / Kernel**: Aurora Fedora Remix 45 / `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (`SELinux=Enforcing`, `FAILED_UNITS=0`)
- **PR / Exact Head**: `aurora-silicon/omarchy-aurora#24` at `0918299dfe8b413c7711570be21be0cc8c04ade1`
- **SHA-256**:
  - `overlay/usr/lib/omarchy-aurora/lid-sleep`: `fb87395824caf307054932cdbf94a81fd6116d4e435d5c64a78a73a0f0c0d4d0`
  - `tests/test_lid_sleep.py`: `435558c52f6a78129184e79d099e9040594cac1ef579f66f5d308e6f926a1d29`

## Results
- `bash -n lid-sleep`: PASS
- `python3 -m unittest discover -s tests -p test_lid_sleep.py -v`: **24/24 OK** (`25.596s`)
- Live hardware D-Bus/sysfs checks (read-only, no suspend triggered): `LidClosed=false`, `OnExternalPower=true`, `HoldoffTimeoutUSec=30000000`, `card2-eDP-1=connected`, `card2-HDMI-A-1=connected` (external display present -> clamshell guard active).
- **Tainted**: no
