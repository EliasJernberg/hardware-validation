# aurora-silicon/mesa#2140 — Exact-Head M5 Pro (`K114s`) AGX2 Borealis NORMAL + Forced-Spill Verification

- **PR:** https://github.com/aurora-silicon/mesa/pull/2140
- **Exact head:** `03b6eda6240376fa86f7537b9478a90ac618edea`
- **Overlay:** Fedora 45 `aarch64` `overlay-build` run `48094748716` (archive SHA-256 `832acc9a5481a72da54ab60feb76fd499538c65b7ec00e10f250ebe133bdd133`, `libvulkan_asahi.so` SHA-256 `62821a0fced4afe295a76e2ebd29f97cdb0be6465dc945d8c5ea20f0fc334ecb`, verified `03b6eda6`)
- **Date (UTC):** 2026-12-08T15:54:48Z
- **Lane:** `TEST-ROWS-B`
- **Tainted:** no

## Result (zero-reboot M5 Pro `G17S` complementing `c3be6282` `J700`+`J615`+`J473` for 4-family coverage)

| Machine | SoC / GPU | Kernel | `gpubench-vk` NORMAL + `AGX_MESA_DEBUG=spill` + `5x` spill churn | GPU Fault Delta | Result |
| --- | --- | --- | --- | --- | --- |
| `K114s` (MacBook Pro 14" M5 Pro OLED) | `apple,t6050` / `G17S` | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | `render.mdi` (`06f8412a`) + `compute.edge` (`27c79e6d`) + `compute.light`/`render.heavy` NORMAL & forced-spill + `5x` spill churn OK | `0` | **PASS** |

- **Local trace archive:** `traces/gpu/20261209-trb-mesa2140/` (`tainted: no`).
