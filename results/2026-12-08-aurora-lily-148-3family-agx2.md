# aurora-silicon/aurora-lily#148 — 3-family AGX2 Borealis verification

- **PR:** `aurora-silicon/aurora-lily#148`
- **Head SHA:** `7a1ce8b5e74bde940a881b43f7af65ff1db168a5`
- **Test Binary:** `lily-59d10629e397f10a` (`aarch64-unknown-linux-gnu` `--lib`, `cargo +1.97.1`), sha256 `6061b0f579016230d0792fe7921b84b4a6b41d621f4750bc2b2eedf28a22ac63`
- **Scope:** Zero-reboot live Vulkan/Borealis `kernels::inkling2::` (37/37) + `kernels::spec::` (4/4) across 3 AGX2 SoC families
- **Tainted:** no

## Hardware Results

| Target | SoC / GPU | Kernel | Boot ID | `kernels::inkling2::` | `kernels::spec::` | dmesg fault delta | Result |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `K114s` (MacBook Pro 14" M5 Pro) | `T6050` / `G17S` | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | `b9cfcaeb` | 37/37 OK (5.21s) | 4/4 OK (0.10s) | `0 -> 0` (`DELTA=0`) | PASS |
| `J713` (MacBook Air 13" M4) | `T8132` / `G16G B0` | `7.3.0-669c36d9743b-47910677095.1-aurora-edge` | `d07d6a43` | 37/37 OK (10.53s) | 4/4 OK (0.09s) | `1 -> 1` (`DELTA=0`) | PASS |
| `J700` (MacBook Neo A18 Pro) | `T8140` / `G17P B1` | `7.3.0-669c36d9743b-47910677095.1-aurora-edge` | `09e7fc96` | 37/37 OK (11.07s) | 4/4 OK (0.07s) | `0 -> 0` (`DELTA=0`) | PASS |

All fused `inkling2` attention-output BF16 GEMV + post-attention `short_conv_4` kernel tests and speculative-decoding kernel tests passed on live M5 Pro, M4, and A18 Pro hardware with zero GPU fault delta.
