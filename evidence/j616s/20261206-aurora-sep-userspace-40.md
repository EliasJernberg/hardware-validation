# J616s (M4 Pro, T6040) — aurora-sep-userspace #40 Exact-Head PASS

- **Date**: 2026-12-06
- **Host**: MacBook Pro 16" M4 Pro (`apple,j616s`, `apple,t6040`)
- **OS / Kernel**: Aurora Fedora Remix 45 / `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (`SELinux=Enforcing`, `FAILED_UNITS=0`)
- **PR / Exact Head**: `aurora-silicon/aurora-sep-userspace#40` at `30279e23f35c69358aec4acefb6e8b303f654511`
- **SHA-256**:
  - `host-state/aurora-sep-host-state-repair`: `a3e6e1f5491634d45cfbc9c2e443c5a599b01df0f15f394eb9b6f9ea19990d38`
  - `host-state/tests/test_repair.py`: `6b2bcd3cdf93980c8135b8a88a3d3826f63bfb6a91d334b0ebfa89c5a327a4d9`

## Results
- `python3 -m unittest discover -s host-state/tests -v`: **36/36 tests OK** (`1.922s`)
- Isolated live copy of real `/var/lib/aurora-sep-host-state.bin` (`2359296` bytes): left byte-for-byte untouched, quarantine empty (`LIVE_FULL_UNTOUCHED=PASS`)
- Isolated refused store (`18` bytes bad magic): left in place byte-for-byte unchanged, logged `--reset` guidance (`LIVE_REFUSED_PRESERVED=PASS`)
- Isolated `--reset` with 2 prior managed + 2 legacy copies: backed up & removed store, pruned to newest 2 managed copies (`MANAGED_CNT=2`), retained both legacy copies byte-for-byte (`LEGACY_CNT=2`, `LIVE_RESET_RETENTION=PASS`)
- **Tainted**: no
