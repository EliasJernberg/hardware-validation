# aurora-lily#137 (`5aa7f23d2e5b`) — 3-Mac / 3-family (`J700` G17P + `J713` G16G + `K114s` G17S + merge-base A/B) Borealis PASS

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/137
- **Exact head:** `5aa7f23d2e5bc422c7d1765331e37dc03c871dc2` (merge-base `6bfd13a1fd161887b4c2bf6919da9133682eec16`)
- **Binaries:** Cross-built `cargo +1.97.1 test --target aarch64-unknown-linux-gnu --no-run --lib` against F45 sysroot (`lily137-test` sha256 `191e121f640f97394d9c8bb9054711dc9a9a4aaa315e9bbcf033d8aaa12474ad`; exact merge-base control `lily137-base-test` sha256 `b5b77dcfbc1c77521f8ead7a3bafcb7448fdefb4cbe819443e7c065270847963`, zero reboots, built-in speakers silent).
- **J700 (`Apple A18 Pro (G17P B1)`, `apple,t8140`):** `embeddinggemma` **42/42 PASS**, `kernels::embedding` **24/24 PASS**, `media::` **12/12 PASS**, `kernels::spec` **4/4 PASS**, `DMESG_FAULTS=0->0 DELTA=0`.
- **J713 (`Apple M4 (G16G B0)`, `apple,t8132`):** `embeddinggemma` **42/42 PASS**, `kernels::embedding` **24/24 PASS**, `media::` **12/12 PASS**, `kernels::spec` **4/4 PASS**, `DMESG_FAULTS=1->1 DELTA=0`.
- **K114s (`Apple M5 Pro`, `T6050`/`G17S`):** `embeddinggemma` **41/42** (`kernels::embedding` **24/24 PASS**, `media::` **12/12 PASS**, `kernels::spec` **4/4 PASS**, `DMESG_FAULTS=0->0 DELTA=0`). Sole failure `embeddinggemma2::model::mm_tests::multimodal_vision_audio_video_and_text_end_to_end_matches_cpu` (`mismatch at 193: actual=0.025793165 expected=-0.026145536 (tol 0.051307276)`, 3/3 deterministic) is **pre-existing on exact merge-base `6bfd13a1fd16`** (`3/3` deterministic `mismatch at 334: actual=0.38248897 expected=0.19467984 (tol 0.17920199)` — 0 regressions).
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily137/` (`tainted: no`, 0 serials).
