# 20261209-trb-fedora707

- **What it is:** Exact-head 2-family native `aarch64` pin/packaging verification for `aurora-silicon/fedora-aurora#707` (`mesa: track aurora-wip ed8956b9`, exact head `a120349672cb8a6edc01cb4ecf218b31bf219510`, archive sha256 `807ef530b78d5bdc15f44a2bacc7856b4e0d231a7b70ef3f9c0ada4b26fea593`).
- **How it was captured:** Zero-reboot, silent native `aarch64` verification on `J713` (M4 Air `T8132`) and `K114s` (M5 Pro `T6050`): exact `ed8956b9e02772d5ac00689ff85fdfdaaca36c8f` pin alignment across `sources.json` + all 5 RPM specs, and `tests/{test_check_basics,test_flatpak_gl,test_flatpak_gl_overrides,test_flatpak_gl_payload,test_source_redistribution,test_sources,test_track_sources}.py` **126 tests OK (skipped=4)** on both hosts (note: hosted RPM build and packaged GPU runtime rows remain separate).
- **Who uses it:** `aurora-silicon/fedora-aurora#707`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
