# `aurora-silicon/aurora-lily#143` (`aecd7e0689`) — 2-Family (`K114s` M5 Pro `G17S` + `J700` A18 Pro `G17P B1`) Borealis Verification

- **Date:** 2026-12-08
- **Repository:** `aurora-silicon/aurora-lily`
- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/143 (`inkling2: fuse prefill loop-controller gain/forget BF16 GEMM and blend on m8`)
- **Exact Head SHA:** `aecd7e06898edbc0f98053a818381281f8013efc`
- **Binary:** Cross-built `cargo +1.97.1 test --target aarch64-unknown-linux-gnu --no-run --lib` against F45 sysroot (`lily-fe9471b4f7b909f0`, sha256 `d79e2f6220a1030fc700969e76d90c8c54daf466020457b251d008d13963b615`), run with `RUST_BACKTRACE=1 --test-threads=1` (zero reboots, built-in speakers silent).
- **Tainted:** no

## Hardware Matrix

- **`K114s` (`Apple M5 Pro`, `T6050`/`G17S`, `boot_id=8f49cdcf`, `7.3.0-f5f6446c0265`):** **PASS** — `kernels::inkling2::` **34/34 PASS (`4.83s`)** (covers all `inkling2_ctrl_m8` fused prefill loop-controller tests), `kernels::spec::` **4/4 PASS (`0.08s`)**, `DMESG_FAULTS=1->1 DELTA=0`.
- **`J700` (`Apple A18 Pro`, `T8140`/`G17P B1`, `boot_id=9a422b4b`, `7.3.0-669c36d9743b`):** **PASS** — `kernels::inkling2::` **34/34 PASS (`9.81s`)**, `kernels::spec::` **4/4 PASS (`0.06s`)**, `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily143/` (`tainted: no`, 0 serials).
