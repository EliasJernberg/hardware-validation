# aurora-silicon/aurora-lily#146 — 2-Family (K114s G17S + J700 G17P B1) Borealis Q6_K Verification

- **PR**: https://github.com/aurora-silicon/aurora-lily/pull/146
- **Exact head**: `cf7ed1dc6be055a2c96c5783f4706e02d6a16298`
- **Test binary**: `aarch64-unknown-linux-gnu` `--lib` (`cargo +1.97.1`), sha256 `745c022f507ed111195717133f44429d0c62d1e32a586ad2da370a6f3e6cadab`
- **Date**: 2026-12-08
- **Tainted**: no
- **Machines (zero reboot)**:
  - `K114s` (`apple,t6050` / `G17S`, `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `boot_id=849c1778`): **PASS** (`q6_k` 2/2 OK in `0.79s`: `q6_k_g16_decode_and_grouped_verify_moe_match_cpu_and_m1`, `gemm_bx_q5_k_q6_k_match_gemm`; `DMESG_FAULTS_AFTER=0 DELTA=0`)
  - `J700` (`apple,t8140` / `G17P B1`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `boot_id=fe1c8201`): **PASS** (`q6_k` 2/2 OK in `0.63s`: `q6_k_g16_decode_and_grouped_verify_moe_match_cpu_and_m1`, `gemm_bx_q5_k_q6_k_match_gemm`; `DMESG_FAULTS_AFTER=0 DELTA=0`)
- **Local trace**: `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily146/`
