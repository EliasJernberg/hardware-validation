# 20261209-trb-linux5225

- **What it is:** Exact-head 2-family native `aarch64` `tools/aurora-fwabi` verification for `aurora-silicon/linux#5225` (`tools/aurora-fwabi: count IPSW-only rows, move the GPU sub-object rows to the struct stage`, exact head `00cc06fad57150d756e504b79770774b70c4e7fd`, archive sha256 `63b0d83ad80d9b4313c94b05504a3c2cabf1091c049c271bbcbfbf2358aed665`).
- **How it was captured:** Zero-reboot native `aarch64` execution on two Apple Silicon families (`K114s` M5 Pro `T6050` and `J616s` M4 Pro `T6040`): `inventory-tests.py` (`157 inventory rows, 49 GENERATED, every kernel rule matches`), `ipsw-sweep-check-tests.py` (`93 identity constants, 8 DCP method tables, 12 GPU ABI constants`), and `ipsw-sweep-check.py` (`0 failure(s), 0 warning(s)`).
- **Who uses it:** `aurora-silicon/linux#5225`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
