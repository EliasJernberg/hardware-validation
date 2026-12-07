# aurora-lily#124 exact-head 2-family Borealis Vulkan verification (J713 M4 + J700 A18 Pro)

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/124
- **Exact head:** `695f5e4e8c256175660ebc4d5418241f0ece5f68` (archive sha256 `d4a4882e3290daff17fea89dce8479c6d9e423e36b75e52b3683288096217eed`)
- **Test binary:** aarch64 lib test sha256 `1230c37ca61c9fd8262a0aee84ecdb436e599038b72ef436ca40c933e283b473`
- **PR receipt:** https://github.com/aurora-silicon/aurora-lily/pull/124#issuecomment-7487449490
- **Saved kernel:** `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (zero reboot, SELinux `Enforcing`, 0 failed units)

| Board | GPU | Boot ID | `gemma4` | `embeddinggemma2` | Fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `j713` | `G16G B0` (M4) | `66abb8af-2ecc-4069-8c8f-2d70ab7fa536` | 55 passed, 0 failed, 10 ignored (118.73s) | 32 passed, 0 failed, 2 ignored (96.13s) | 0 | PASS |
| `j700` | `G17P B1` (A18 Pro) | `bb1748ac-1149-42ba-92f1-9b5a0d6f7cd5` | 55 passed, 0 failed, 10 ignored (140.06s) | 32 passed, 0 failed, 2 ignored (116.77s) | 0 | PASS |
