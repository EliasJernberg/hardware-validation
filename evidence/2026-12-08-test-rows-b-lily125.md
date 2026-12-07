# aurora-lily#125 exact-head 2-family Borealis Vulkan verification (K114s M5 Pro + J700 A18 Pro)

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/125
- **Exact head:** `bd152488028611c23003c94551a70d2f6ef2cf84` (archive sha256 `94aaf6536ec0201de831edd00e226fe1e1d2da1fd509d367c979d36bcbb5bd91`)
- **Test binary:** aarch64 lib test sha256 `ca0a215c86c527bb914ce3466662909d87963dd0047cf64963c6577905af5102`
- **PR receipt:** https://github.com/aurora-silicon/aurora-lily/pull/125#issuecomment-7489038505
- **Saved kernel:** `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (zero reboot, SELinux `Enforcing`, 0 failed units)

| Board | GPU | Boot ID | `qwen4exp::ane_prefill` | `kernels::qwen_gguf` (PR #125 tests) | Fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `k114s` | `G17S B1` (M5 Pro, 16x16 matrix) | `1f2105ad-edab-47ef-9dfa-249fc87fc56d` | 1 passed, 0 failed | 52 passed, 1 pre-existing `main` fail (`sgemm_part_bf16_m8_range_fallback`); both PR #125 tests PASS | 0 | PASS |
| `j700` | `G17P B1` (A18 Pro, non-matrix) | `8f8e122a-35f9-4b67-ba37-196c3debbf76` | 1 passed, 0 failed | 51 passed, 2 M5-matrix-only skips/fails; both PR #125 tests PASS | 0 | PASS |
