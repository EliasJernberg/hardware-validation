# aurora-lily#120 exact-head M5 Pro (`k114s`) Borealis 16x16 matrix verification — FAIL

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/120
- **Exact head:** `b7bc084df095ae31e1753bbf471d38efbade6da2` (archive sha256 `72fad28760b6043ec5ded8c5afb3b573ea1ae5394dd3a01c5694e611c9c420d8`)
- **Test binary:** aarch64 lib test sha256 `2f121fc6f9a7237e6bd9282845533194611cfe63ec74027494d0b3a0c78bf458`
- **PR receipt:** https://github.com/aurora-silicon/aurora-lily/pull/120#issuecomment-7488296553
- **Host:** `k114s` (M5 Pro `T6050`, `G17S B1`, 16x16 matrix units, `boot_id=1f2105ad-edab-47ef-9dfa-249fc87fc56d`, saved kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, zero reboot, `DMESG_FAULT_DELTA=0`)

| Suite | Result | Detail |
| --- | --- | --- |
| `kernels::gemma4` | PASS | 25 passed, 0 failed, 7 ignored (90.88s) |
| `kernels::embeddinggemma2` | PASS | 16 passed, 0 failed (37.51s) |
| `kernels::inkling2` | PASS | 30 passed, 0 failed (5.32s) |
| `kernels::glm53` | **FAIL** | 58 passed, 1 failed (`gemv_sets_match_single_gemvs` `Bf16 m=1`; reproduced on both `git-d1c183b2c3` and `git-25709938cb`) |
| `kernels::qwen_gguf` | **FAIL** | 43 passed, 1 failed (`sgemm_part_bf16_m8_range_fallback_preserves_bf16_range` `Q8_0 0x1.4p-23 -> got 1.1920929e-7 want 1.4901161e-7`; reproduced on both `git-d1c183b2c3` and `git-25709938cb`) |
