# aurora-lily#133 (`8e7a5edd0566`) — 2-Mac / 2-family (`J713` G16G + `J700` G17P) Borealis Vulkan PASS

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/133
- **Exact head:** `8e7a5edd0566df070b1ac11769f7df8e854c8f4a`
- **Binary:** Cross-built `cargo +1.97.1 test --target aarch64-unknown-linux-gnu --no-run --lib` against F45 sysroot (`lily133-test` sha256 `1700b17da52daccd32b8a3001db10cc56b38b9c33565ec027c68eeaff96ea840`, strictly headless zero-reboot, zero display-stack/GDM touches, built-in speakers silent).
- **J713 (`Apple M4 (G16G B0)`, `apple,t8132`, `BOOT_ID=2d1555d5` unchanged):** `kernels::spec` **3/3 PASS**, `kernels::qwen_gguf` **50/52 PASS** (sole 2 failures are pre-existing M5-only 16x16 matrix-unit tests `grouped_experts_match_the_gathers` and `out_of_range_ids_stay_inside_their_tables`; 0 regressions vs `main` baseline `ce27f8b`), `DMESG_FAULTS=1->1 DELTA=0`.
- **J700 (`Apple A18 Pro (G17P B1)`, `apple,t8140`, `BOOT_ID=294049e0` unchanged):** `kernels::spec` **3/3 PASS**, `kernels::qwen_gguf` **50/52 PASS** (same 2 pre-existing 16x16 matrix-unit tests; 0 regressions), `DMESG_FAULTS=0->0 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily133/` (`tainted: no`, 0 serials).
