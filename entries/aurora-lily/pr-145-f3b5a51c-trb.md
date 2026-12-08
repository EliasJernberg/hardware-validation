# `aurora-silicon/aurora-lily#145` (`f3b5a51c34`) — 2-Family (`K114s` M5 Pro `G17S` + `J700` A18 Pro `G17P B1`) Borealis Verification

- **Date:** 2026-12-08
- **Repository:** `aurora-silicon/aurora-lily`
- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/145 (`inkling2: fuse MoE gate_up + situ_f16 epilogue on 8x8x8 cooperative matrices`)
- **Exact Head SHA:** `f3b5a51c34822dd08b55d7dcd9ee4fb7d099c86c`
- **Binary:** Cross-built `cargo +1.97.1 test --target aarch64-unknown-linux-gnu --no-run --lib` against F45 sysroot (`lily-fe9471b4f7b909f0`, sha256 `9b508b92c0b38bbea1c47247d0bd4150dffdb4ef7480224a454afc8942d924f4`), run with `RUST_BACKTRACE=1 --test-threads=1` (zero reboots, built-in speakers silent).
- **Tainted:** no

## Hardware Matrix

- **`K114s` (`Apple M5 Pro`, `T6050`/`G17S`, `boot_id=08e273e2`, `7.3.0-f5f6446c0265`):** **PASS** — `kernels::inkling2::` **36/36 PASS (`5.18s`)** (covers fused MoE `gate_up + situ_f16` `sgemm_m8` epilogue tests), `kernels::spec::` **4/4 PASS (`0.10s`)**, `DMESG_FAULTS=1->1 DELTA=0`.
- **`J700` (`Apple A18 Pro`, `T8140`/`G17P B1`, `boot_id=cd6c964f`, `7.3.0-669c36d9743b`):** **PASS** — `kernels::inkling2::` **36/36 PASS (`11.39s`)**, `kernels::spec::` **4/4 PASS (`0.05s`)**, `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily145/` (`tainted: no`, 0 serials).
