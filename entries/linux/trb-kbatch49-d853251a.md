# trb-kbatch49 (`d853251a6910a32d42c717059afb4ec6906bd8f3`, cloud-build `47881941098`) — 3-Mac / 2-Family Guarded Own-DTB 1-Shot Verification

- **Build**: `https://github.com/aurora-silicon/cloud-build/actions/runs/47881941098` (`vmlinuz-7.3.0+` sha256 `d3c0059404338c96b69fa1915683637a313a06b193297c7b09d810e4c7e4dd15`, `SHA256SUMS` 8/8 OK)
- **Exact 3-way verified PRs in batch**:
  - `aurora-silicon/linux#5029` (`75165152ca2c38c4a1a32d9525f5ad4534ec2c33`, 5/5 blobs, `soc: apple: sep: skip Touch ID when J700 handoff withholds the sensor`) — **OPEN**
  - `aurora-silicon/linux#5045` (`3bf4abe43537`, 9/9 blobs, `aurora_g17_*` tracepoints) — merged externally during build
  - `aurora-silicon/linux#5042` (`ace4ff7e6073`, 3/3 blobs, G18 `aurora/` fw preference) — merged externally during build
  - `aurora-silicon/linux#5047` (`aadad71eb916` / driver & DT byte-identical to `352629b6`, 14/14 blobs, `apple-ave` T8152) — merged externally during build
- **Date**: 2026-12-08 (`2026-12-07T19:31Z–19:36Z`)
- **Result**: **PASS on all 3 Macs (`J700`, `J616s`, `J713`) — 0 new faults, 2x PMU-RTC `s2idle` PASS on all 3 Macs, clean production restore & prune**

| Mac | SoC / GPU | Own DTB sha256[:16] | Trial `boot_id` | `apple_sep` / Touch ID (`#5029`) | `aurora_g17` / `apple-ave` | Borealis GPU + 10x churn | 2x PMU-RTC `s2idle` + post-wake | Health & Restore |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `J700` (MacBook Neo) | `T8140` / `G17P B1` | `bc4d847303d51eb4` | `75229c95` | `282600000.sep` restored 3 Touch ID identities, `/dev/sep-bio*`, preflight gate passed, IRQ 177 configured, 0 SEP errors | 9/9 `aurora_g17_*` tracepoints; `apple-ave` `video15`/`video16` | `render.mdi` `65.24 Mdraws/s` CRC `06f8412a` valid; `compute.light` OK; 10x churn PASS | 2/2 `rtc0` PASS, `neo-wifi0` connected, post-wake GPU PASS | `Enforcing`, `0` failed, `DMESG_FAULTS=0`, restored `84734bd0` (`boot_id=130434bb`), pruned |
| `J616s` (M4 Pro 16") | `T6040` / `G16S B1` | `568bc88efc394e07` | `362ea34c` | `406600000.sep` restored 1 Touch ID identity, `/dev/sep-bio*`, preflight gate passed, IRQ 323 configured, 0 SEP errors | 9/9 `aurora_g17_*` tracepoints; `apple-ave` `25G83` + `video15` | `render.mdi` `77.91 Mdraws/s` CRC `06f8412a` valid; `compute.light` OK; 10x churn PASS | 2/2 `rtc1` PASS, `wld0` connected, post-wake GPU PASS | `Enforcing`, `0` failed, `DELTA=0`, restored `84734bd0` (`boot_id=bb0337a2`), pruned |
| `J713` (M4 Air 13") | `T8132` / `G16G B0` | `904e114d49d1ec24` | `a04d9cde` | `3aa600000.sep` restored 1 Touch ID identity, `/dev/sep-bio*`, preflight gate passed, IRQ 212 configured, 0 SEP errors | 9/9 `aurora_g17_*` tracepoints; `apple-ave` `26B123` + `video18` | `render.mdi` `34.39 Mdraws/s` CRC `06f8412a` valid; `compute.light` OK; 10x churn PASS | 2/2 `rtc1` PASS, `wld0` connected, post-wake GPU PASS | `Enforcing`, `0` failed, `DELTA=0`, restored `84734bd0` (`boot_id=04d37fd5`), pruned |
