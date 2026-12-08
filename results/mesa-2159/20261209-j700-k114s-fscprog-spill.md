# aurora-silicon/mesa#2159 — Exact-Head 2-Family Borealis Fragment Cprog Static-Spill Verification

- **PR:** https://github.com/aurora-silicon/mesa/pull/2159
- **Head SHA:** `55721b156ec295916b72155695756536c30891d3`
- **Overlay:** `overlay-build` run `48147869940` (`mesa-overlay-55721b156ec2-fc45-aarch64.tar.zst`, sha256 `e05eba9365dea19b5315d9eb475d5a4b51443838761a6f42e8793abf82777190`, `Mesa 26.3.0-devel (git-55721b156e), Borealis, derived from Honeykrisp`)
- **Verdict:** PASS (2 additional Apple Silicon GPU families joining J616s -> 3 families total, zero reboot)

## Results

| Machine | GPU / SoC | Kernel | NORMAL | `AGX_MESA_DEBUG=spill` | GPU Err Delta |
|---|---|---|---|---|---|
| `J700` | `Apple A18 Pro (G17P B1)` (`apple,t8140`) | `7.3.0-669c36d9743b-47910677095.1-aurora-edge` | `5x 64x64` (`16,384` u32/iter) bit-exact `BAD=0` | `5x 64x64` (`16,384` u32/iter) bit-exact `BAD=0` | `0` |
| `K114s` | `Apple M5 Pro (G17S B1)` (`apple,t6050`) | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | `5x 64x64` (`16,384` u32/iter) bit-exact `BAD=0` | `5x 64x64` (`16,384` u32/iter) bit-exact `BAD=0` | `0` |
