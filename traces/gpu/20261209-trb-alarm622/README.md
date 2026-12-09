# 20261209-trb-alarm622

- **What it is:** Exact-head 2-family native `aarch64` pin/packaging verification for `aurora-silicon/alarm-aurora#622` (`mesa: track aurora-wip ed8956b9`, exact head `75be5eb48c896a465106e60c9e30cb32f949314a`, archive sha256 `4232c999e15b61e8a70afc31dbbfa5f12abe3f39305012279482f855b6af36d6`).
- **How it was captured:** Zero-reboot, silent native `aarch64` verification on `J713` (M4 Air `T8132`) and `K114s` (M5 Pro `T6050`): `bash -n` on all 3 PKGBUILDs (`mesa-aurora`, `mesa-aurora-fex-guest`, `aurora-flatpak-gl`), exact `ed8956b9e02772d5ac00689ff85fdfdaaca36c8f` alignment across `sources.json` + PKGBUILDs, and `tests/test_pins.py` **7/7 OK** on both hosts (note: native `makepkg` build and packaged GPU runtime rows remain separate).
- **Who uses it:** `aurora-silicon/alarm-aurora#622`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
