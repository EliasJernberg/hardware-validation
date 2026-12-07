# aurora-lily#120 exact-head M5 Pro (`k114s`) Borealis 16x16 matrix verification — PASS (0 regressions vs base `3bb5d9f34141`)

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/120
- **Exact head:** `b7bc084df095ae31e1753bbf471d38efbade6da2` (archive sha256 `72fad28760b6043ec5ded8c5afb3b573ea1ae5394dd3a01c5694e611c9c420d8`, binary sha256 `2f121fc6f9a7237e6bd9282845533194611cfe63ec74027494d0b3a0c78bf458`)
- **Merge-base A/B control:** `3bb5d9f34141698b2eb1ffd8c03a689e7fb9da01` (archive sha256 `31e91c9c1b9ab5cb51e56c3053496943598522e28175cc6edda91322cc9cdd85`, binary sha256 `03865d1fdb1e767e6047b04f7671aa7b72ac1dc14b8b9ae461fe0420bf4f0ddb`)
- **PR receipts:** https://github.com/aurora-silicon/aurora-lily/pull/120#issuecomment-7488296553 (initial run), https://github.com/aurora-silicon/aurora-lily/pull/120#issuecomment-7488622570 (base A/B control — hold lifted)
- **Host:** `k114s` (M5 Pro `T6050`, `G17S B1`, 16x16 matrix units, `boot_id=1f2105ad-edab-47ef-9dfa-249fc87fc56d`, saved kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, zero reboot, `DMESG_FAULT_DELTA=0`)

| Suite | Head `b7bc084d` | Base `3bb5d9f3` control | Verdict |
| --- | --- | --- | --- |
| `kernels::gemma4` | 25 passed, 0 failed, 7 ignored (90.88s) | — | PASS |
| `kernels::embeddinggemma2` | 16 passed, 0 failed (37.51s) | — | PASS |
| `kernels::inkling2` | 30 passed, 0 failed (5.32s) | — | PASS |
| `kernels::glm53` | 58 passed, 1 failed (`gemv_sets_match_single_gemvs` `Bf16 m=1`) | Identical FAIL (72/72 identical floats) | PASS (pre-existing on base) |
| `kernels::qwen_gguf` | 43 passed, 1 failed (`sgemm_part_bf16_m8_range_fallback_preserves_bf16_range` `0x1.4p-23 -> 1.192e-7`) | Identical FAIL (`0x1.4p-23 -> 1.192e-7`) | PASS (pre-existing on base) |
