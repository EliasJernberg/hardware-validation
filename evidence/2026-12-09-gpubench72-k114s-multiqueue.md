# GPUBench #72 K114s Vulkan multi-queue validation

- PR https://github.com/aurora-silicon/gpubench/pull/72
- Exact head `1b8efc1f87b817e7aa4ae7059eef91baca8e326e`. Issue Burndown tested 2026-12-09 AEDT on K114s, M5 Pro, with saved Linux `f5f6446c0265` and Borealis `d1c183b2c3`.
- Executable SHA-256 `d017d620ce7da587fa6d3fbe4d4cf2e07dc97e8a4ea0caddcc77fda9386da73e`. Tainted evidence: no.

| Workload | Two queues CRC | Four queues CRC |
| --- | --- | --- |
| Timestamp-query passes, DXVK shape, copied timestamps | `73119d4b` | `fddfeae2` |
| Tiny passes, 256×256 | `35ee94c4` | `8bd55cde` |
| DX11 draws, 256×256 | `54607368` | `3e2b795b` |

All 12 native rows passed. Each CRC matched with and without verification. Copied timestamps were nonzero and ordered. The run recorded zero GPU faults or resets, and the saved boot and health checks matched afterward.
