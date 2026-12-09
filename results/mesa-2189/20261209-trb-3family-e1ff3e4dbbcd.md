# `aurora-silicon/mesa#2189` — 3-family exact-head controlled A/B verification (`e1ff3e4dbbcd`)

- **PR:** `aurora-silicon/mesa#2189` (`borealis: expose VK_EXT_sample_locations variableSampleLocations on AGX3`)
- **Exact head:** `e1ff3e4dbbcdb892457851927ecbf275c0041449`
- **Overlay artifact:** `aurora-silicon/mesa` `overlay-build.yml` run `48195349338` (`fc45-aarch64`)
  - Tarball sha256: `8aba17263a48bbb64f45f4d193b7cdcf94c88db7c115a8bb538edcaa559d725c`
  - `libvulkan_asahi.so` sha256: `f46e3ae441da354f615cbe1fa507c8d6c556370b0f2f7a38cc9da62cba8c9b1e`
  - Driver identity string: `Mesa 26.3.0-devel (git-e1ff3e4dbb), Borealis, derived from Honeykrisp`
- **Tainted:** no

## Results (zero reboots, zero GPU faults)

| Host | SoC / GPU | Stock `variableSampleLocations` | Overlay `variableSampleLocations` | Mid-pass `vkCmdSetSampleLocationsEXT` (`left / right`) | `AGX_MESA_DEBUG=spill` | `GPU_ERR_DELTA` |
|---|---|---|---|---|---|---|
| `K114s` | `T6050` / `Apple M5 Pro (G17S B1)` | `0` (negative gate) | `1` | `(64,191) / (191,64)` (`BAD=0`) | PASS (`BAD=0`) | `0` |
| `J713` | `T8132` / `Apple M4 (G16G B0)` | `0` (negative gate) | `1` | `(64,191) / (191,64)` (`BAD=0`) | PASS (`BAD=0`) | `0` |
| `J700` | `T8140` / `Apple A18 Pro (G17P B1)` | `0` (negative gate) | `1` | `(64,191) / (191,64)` (`BAD=0`) | PASS (`BAD=0`) | `0` |

Traces: `traces/gpu/20261209-trb-mesa2189/{k114s.log,j713.log,j700.log}`.
