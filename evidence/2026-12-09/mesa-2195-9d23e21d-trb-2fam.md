# mesa#2195 (`9d23e21dc027`) — 2-family exact-head controlled A/B verification

- **PR:** https://github.com/aurora-silicon/mesa/pull/2195
- **Exact head:** `9d23e21dc0275e84acbe93cc6a92c97e12dffd1e`
- **Overlay:** https://github.com/aurora-silicon/mesa/actions/runs/48211024086 (`libvulkan_asahi.so` sha256 `77b83f41cb5db3ea8d15675596e0a215189b0b5f62471cd231631c77bf4c0a5b`)
- **Comment:** https://github.com/aurora-silicon/mesa/pull/2195#issuecomment-7538593495
- **Local trace dir:** `traces/gpu/20261209-trb-mesa2195/`
- **Tainted:** no

## Results (PASS, zero reboot, built-in speakers silent)

| Host / SoC | Kernel / Boot ID | Stock | Overlay `git-9d23e21dc0` NORMAL | Overlay `AGX_MESA_DEBUG=spill` | GPU Fault Delta |
| --- | --- | --- | --- | --- | --- |
| `J700` (`T8140` / `G17P B1`) | `7.3.0-669c36d9743b`, `5d982e94` | `robust=0` | `robust=1`, `INBOUNDS_8x8` 64/64 + `ROBUST_OOB_8x8_HALF` 32/32 (`BAD=0`) | 64/64 + 32/32 (`BAD=0`) | `0` |
| `J713` (`T8132` / `G16G B0`) | `7.3.0-669c36d9743b`, `444769e1` | `robust=0` | `robust=1`, `INBOUNDS_8x8` 64/64 + `ROBUST_OOB_8x8_HALF` 32/32 (`BAD=0`) | 64/64 + 32/32 (`BAD=0`) | `0` |
