# aurora-silicon/mesa#2173 — Exact-Head 2-Family Controlled A/B Borealis Verification (`a6d5f3ad2e3b`)

- **PR:** https://github.com/aurora-silicon/mesa/pull/2173
- **Head SHA:** `a6d5f3ad2e3b34fd2d78b63bc3b5e8f2638df89e`
- **Overlay run:** https://github.com/aurora-silicon/mesa/actions/runs/48192243506 (`mesa-overlay-a6d5f3ad2e3b-fc45-aarch64.tar.zst`, sha256 `a9159ae713d4679f3cb17df51720884a64e2ff2d109a50c8084d91b57d87b461`)
- **Overlay `libvulkan_asahi.so`:** sha256 `1aa437835092b072097648dfa7a10446ba5658d7ff03931b51a2fe4e3d2b4d8b` (`git-a6d5f3ad2e`)
- **Verdict:** PASS (2 Apple Silicon SoC families, controlled A/B, zero reboot)

| Machine | SoC / GPU | Boot ID (unchanged) | Stock -> Overlay `shaderStorageImageMultisample` | `uimage2DMS` 4x MSAA `imageStore`/`imageLoad` (`5x16x16x4`, `NORMAL` & `AGX_MESA_DEBUG=spill`) | `GPU_ERR_DELTA` |
|---|---|---|---|---|---|
| `J700` | MacBook Neo A18 Pro (`T8140` / `G17P B1`, native AGX3) | `e8579f58-9503-42c0-956c-49998139ba73` | **`0 -> 1`** (`/proc/self/maps` verified) | `5x16x16x4 = 5,120/5,120 BAD=0` (`NORMAL` + `spill`) | `0` |
| `K114s` | M5 Pro (`T6050` / `G17S B1`, HAL300) | `0d2c0ed7-d695-453c-a993-5b9742d621bc` | **`0 == 0`** (M5 negative gate confirmed; `/proc/self/maps` verified) | N/A (negative gate) | `0` |
