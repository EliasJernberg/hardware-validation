# aurora-silicon/aurora-lily#149 — 2-family AGX2 Borealis verification

- **PR:** `aurora-silicon/aurora-lily#149`
- **Head SHA:** `0a5217d5c6446993c4baa6417a7d77a3ca07c9f4`
- **Test Binary:** `lily-fe9471b4f7b909f0` (`aarch64-unknown-linux-gnu` `--lib`, Rust `1.97.1`), sha256 `7cd74da8ba8b8a23e0cfd0054ded7d1fbbcc54de296b7534bbb366f181244fc1`
- **Scope:** Zero-reboot live Vulkan/Borealis `kernels::qwen_gguf:: --test-threads=1` on `K114s` (`G17S`) and `J713` (`G16G B0`)
- **Tainted:** no

## Hardware Results

| Target | SoC / GPU | Kernel | Boot ID | `kernels::qwen_gguf::` | `#149` MoE router/group/scatter tests | dmesg fault delta | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `K114s` (MacBook Pro 14" M5 Pro) | `T6050` / `G17S` | `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` | `27662a0e` | 61 passed, 1 failed, 3 ignored (`93.03s`) | ALL PASS (`moe_router_topk_group_e8_matches_unfused`, `moe_group_sliced_matches_cpu_stable_sort_across_boundaries`, `moe_grouped_sgemm_*`, `qwen4_grouped_experts_match_gathers_for_all_tier_types`, `g16_verify_grouped_moe_is_bit_exact_with_ungrouped`) | `35 -> 35` (`DELTA=0`) | 1 fail: `sgemm_part_bf16_m8_range_fallback_preserves_bf16_range` (`Q8_0 uniformly-small 0x1.4p-23`, got `1.1920929e-7` vs `1.4901161e-7`) |
| `J713` (MacBook Air 13" M4) | `T8132` / `G16G B0` | `7.3.0-669c36d9743b-47910677095.1-aurora-edge` | `e69e2b5b` | 60 passed, 2 failed, 3 ignored (`110.60s`) | ALL PASS (and `sgemm_part_bf16_m8_range_fallback_preserves_bf16_range` PASS) | `19 -> 19` (`DELTA=0`) | 2 fails: `grouped_experts_match_the_gathers` & `out_of_range_ids_stay_inside_their_tables` (`needs 16x16 matrix units, which this GPU lacks`) |
