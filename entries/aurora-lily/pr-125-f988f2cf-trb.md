# aurora-lily#125 (`f988f2cfb275`) — 3-Mac / 3-family (`K114s` G17S + `J700` G17P + `J713` G16G) Borealis/ANE PASS

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/125
- **Exact head:** `f988f2cfb27544d1cbaf16678d0edaa59e661361`
- **Binary:** Cross-built `cargo +1.97.1 test --target aarch64-unknown-linux-gnu --no-run --lib` against F45 sysroot (`lily125-test` sha256 `736026a44c90438f6a2237860ae6ef7fcc52f9857ed38fd8ca0eca0618ff46f7`, strictly headless zero-reboot, zero GDM/display touches, built-in speakers silent).
- **K114s (`Apple M5 Pro`, `T6050`/`G17S`, `BOOT_ID=fcdc4556` unchanged):** `kernels::spec` **4/4**, `kernels::ane` **2/2**, `qwen4exp` **152/152** non-fixture PASS, `kernels::qwen_gguf` **62/63** (sole failure is pre-existing `main`-baseline `sgemm_part_bf16_m8_range_fallback_preserves_bf16_range`; 0 regressions vs `ce27f8b`), `DMESG_FAULTS=2->2 DELTA=0`.
- **J700 (`Apple A18 Pro (G17P B1)`, `apple,t8140`, `BOOT_ID=294049e0` unchanged):** `kernels::spec` **4/4**, `kernels::ane` **2/2**, `qwen4exp` **152/152** non-fixture PASS, `kernels::qwen_gguf` **61/63** (sole 2 failures are pre-existing M5-only 16x16 matrix-unit tests; 0 regressions), `DMESG_FAULTS=0->0 DELTA=0`.
- **J713 (`Apple M4 (G16G B0)`, `apple,t8132`, `BOOT_ID=2d1555d5` unchanged):** `kernels::spec` **4/4**, `kernels::ane` **2/2**, `qwen4exp` **152/152** non-fixture PASS, `kernels::qwen_gguf` **61/63** (same 2 pre-existing 16x16 matrix-unit tests; 0 regressions), `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily125-f988f2cf/` (`tainted: no`, 0 serials).
