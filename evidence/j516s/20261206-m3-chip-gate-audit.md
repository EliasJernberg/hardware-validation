# J516s M3-Series Chip-Gate Audit & Verification (2026-12-06)

- **Target:** `J516s` (`Mac15,7`, Apple M3 Pro `T6030` / `G15S B1`, Arch Linux ARM `aarch64`, 16 KiB pages, Aura `1.0.0b17`)
- **Repos audited:**
  - `aurora-silicon/linux@main` (`89f94ba955c3`)
  - `aurora-silicon/mesa@aurora-wip` (`26bde21e848a`)
  - `aurora-silicon/aura@main` (`faaeed17c`, `v1.0.0b20`)

## Audit Findings

### Linux (`aurora-silicon/linux`)
Three concrete, verified fixes opened as DCO-signed PRs:
1. **`linux#4858`** (`fix/t6030-cpufreq-lazy-verify`, `f1376df55a85`): `cpufreq: apple-soc: enable lazy DVFS verification on T6030`
   - Adds `soc_t6030_info` (`verify_transition = true`, `transition_timeout_us = 2000`, `min_pstate = 1`, `max_pstate = 31`, `cur_pstate_mask = APPLE_DVFS_STATUS_CUR_PS_T8112`) and `apple,t6030-cluster-cpufreq` match entry ahead of `apple,t8112-cluster-cpufreq`, plus KUnit coverage (`cft_layouts` + `cft_test_t6030_lazy_fast_switch`).
   - Note: `cpuidle-apple` keeps `apple,t6030` in `apple_cyc_ovrd_machines` (`CPU PD` deep WFI), so cluster idle parking stays inert (`parks 0 restores 0 failed 0 enabled 1`) while lazy fast-switch verification is active.
2. **`linux#4859`** (`fix/t6030-pmp-report-fast-die`, `b50ecb605fea` + `a92992fee865`): `pmdomain: apple: pmp-report: add T6030 fast die-temperature effort and SOC-DEV-DVFS apertures`
   - Populates `apple_pmp_offsets_t6030` with `update = 0x10000`, `dvfs_first = 0x120`, `dvfs_count = 16`, `fast_die = 0x1510`, `fast_die_lanes = 2`, `fast_die_wide = true` verified from live `J516s` `/proc/device-tree/soc/pmp@350500000/apple,tunable-ptd-range` and `apple,tunable-fast-die-ctrl-ce-map` (lane 0 `EACC`, lane 1 `PACC_ANE`), updates `apple,cluster-cpufreq.yaml`, and adds `pmp_fast_die_t6030_test`.
3. **`linux#4860`** (`fix/t6030-j514s-drop-redundant-clkreq`, `4097e25db89e`): `arm64: dts: apple: t6030-j514s: drop redundant supports-clkreq`
   - Drops duplicate `&port00`/`&port01` `supports-clkreq;` declarations already inherited from `t6030.dtsi` (matching `bc1b4e57036e` on `t6030-j516s.dts`). Compiled `t6030-j514s.dtb` is byte-identical (`sha256 ccb0adc544e575d426513e4a847e57ee6afaa153e65b4d4fc940226a9810f6b6`).

Unverified sibling gaps noted for machines with target hardware (`T6031`/`T6032`/`T8122` — NOT opened without target HW):
- `apple-prores-drv.c` (`t6031-prores`/`t6032-prores`)
- `drivers/soc/apple/pmp.rs` and `pmp-telemetry.c` (`t6031-pmp-v2`)
- `dbgview.c` (`t6031-dwi`/`t6032-dwi`)
- `simple-pm-bus.c` (`t6031-pmgr`)
- `apple-soc-cpufreq.c` (`t8122`/`t6031` once verified on J613/J516c)

### Mesa (`aurora-silicon/mesa@aurora-wip` `26bde21e848a`)
- Clean for `G15S` after `mesa#1913` and `mesa#1929`. `agx_build_pipeline()` routes `G15S` through `agx_build_g17p_graphics_program()` (`fs_cprog`, per-batch fragment reuse, `agx_g17p_graphics_program_cached()`); `agx_build_agx3_graphics_program()` and `agx_g18_append_compute()` are `G18G`-only. No Mesa code changes needed.

### Aura (`aurora-silicon/aura@main` `faaeed17c`)
- Clean for `T6030` (`dt_copy_atc_t6030_dp_tunables` matches `"apple,t6030-atcphy-dp"` across J514s/J516s; `pmp-msr` disabled on T6030). No Aura code changes needed.

### `hardware-validation/status/j516s.yml`
- All 9 remaining non-passing rows (`ext-display` `aura#636`, `hdmi-cec` `linux#4117`, `hdr` `linux#4171`, `headphones`, `input`, `sdcard`, `touchid-internal`, `wake-on-lan` `linux#4653`, `wifi-6ghz`) require physical attachment/enrollment or await existing upstream fixes; no rows can be promoted without physical intervention.

## Bare-Metal `J516s` Verification (`7.3.0-m3audit+`)

- **Kernel:** `Linux alarm 7.3.0-m3audit+ #17 SMP PREEMPT Sun Dec 6 09:53:45 EST 2026 aarch64 GNU/Linux` (`boot_id f1a7a7ea-ae7d-4d50-9d7b-bbf96d071544`)
- **Checkpatch (`scripts/checkpatch.pl --no-tree`):** 0 errors, 0 warnings across all 4 commits in `#4858`, `#4859`, and `#4860`.
- **KUnit (built-in, bare metal):**
  - `apple_soc_cpufreq`: `pass:56 fail:0 skip:2 total:58` (`Totals: pass:73 fail:0 skip:2 total:75`), including `ok 2 cft_test_t6030_lazy_fast_switch` and `ok 3 apple,t6030-cluster-cpufreq`.
  - `apple-pmp-fast-die`: `pass:6 fail:0 skip:0 total:6`, including `ok 4 pmp_fast_die_t6030_test`.
  - `apple-pmp-start`: `pass:15 fail:0 skip:0 total:15`.
  - `apple-pmp-report`: `pass:14 fail:0 skip:0 total:14`.
- **Live CPUFreq (`apple-cpufreq`):**
  - `userspace` DVFS sweep (`cur` == `cpuinfo_cur_freq`):
    - `policy0` (`cpus 0,7-11`, P-cluster): `696000` / `3144000` / `4056000` kHz
    - `policy1` (`cpus 1-6`, E-cluster): `744000` / `2268000` / `2748000` kHz
  - `schedutil` fast-switch transitions (`policy0`: `8888 -> 8935`, `policy1`: `8396 -> 8446`), 0 DVFS errors/warnings in `dmesg`.
  - `/sys/kernel/debug/apple-cpufreq/park`: `enabled 1`, `failed 0`, `parks 0`, `restores 0` (`apple_idle` `CPU PD` active).
- **Live PMP Report (`3503c0000.pmp-report`):**
  - Idle, during 4 s 12-thread CPU load, and post-`s2idle`: `running: 1`, `start: ready`, `start_result: 0`, `enabled: 1`, `lane0: 0`, `lane1: 0`, 0 SErrors/faults.
- **Sleep (`rtcwake -m freeze -s 5`):**
  - Clean `s2idle` wake, `apple-pmp-report` remained `running: 1` with readable `lane0`/`lane1`, 0 new kernel errors/warnings.
