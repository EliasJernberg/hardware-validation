# `aurora-silicon/mesa#2103` (`abc1d47612`) — 3-Family AGX2 F45 Borealis Verification (`J700` + `J713` + `K114s`)

- **Date:** 2026-12-08
- **Repository:** `aurora-silicon/mesa`
- **PR:** `#2103` (`hk/g17p: keep weak ordering barrier on pure compute-stream SSBO dependencies`)
- **Exact Head SHA:** `abc1d47612e2ffa328284b072c82c0b5557b4a70`
- **F45 Overlay Build:** `https://github.com/aurora-silicon/mesa/actions/runs/48003766650` (`drivers=asahi`, `fedora=45`, `llvm=23.1.6`)
- **`libvulkan_asahi.so` SHA-256:** `51ae3ead594f36693749534ccb7cbb80be2739ade465a913953bc2656d1a7886`
- **Driver String:** `Mesa 26.3.0-devel (git-abc1d47612), Borealis, derived from Honeykrisp`
- **Tainted:** no

## Hardware Matrix (Zero-Reboot F45 Overlay via `VK_DRIVER_FILES` + `LD_LIBRARY_PATH`)

| Board | SoC / GPU | Kernel | `render.mdi` d1/d4 | `compute.light` d1/d4 | `compute.edge` d1/d4 | `15x` Compute+MDI Churn | `AGX_MESA_DEBUG=fullcdmbarrier` Cross-Check | Fault Delta | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `J700` (MacBook Neo, A18 Pro — direct target) | `T8140` / `G17P B1` | `7.3.0-669c36d9743b` | CRC `06f8412a` valid | ok | CRC `27c79e6d` valid | 15/15 CRC valid PASS | `compute.edge` d1/d4 CRC `27c79e6d` valid PASS | `0` | **PASS** |
| `J713` (MacBook Air 13-inch, M4) | `T8132` / `G16G B0` | `7.3.0-669c36d9743b` | CRC `06f8412a` valid | ok | CRC `27c79e6d` valid | 15/15 CRC valid PASS | `compute.edge` d1/d4 CRC `27c79e6d` valid PASS | `0` | **PASS** |
| `K114s` (MacBook Pro 16-inch, M5 Pro) | `T6050` / `G17S` | `7.3.0-f5f6446c0265` | CRC `06f8412a` valid | ok | CRC `27c79e6d` valid | 15/15 CRC valid PASS | `compute.edge` d1/d4 CRC `27c79e6d` valid PASS | `0` | **PASS** |

## Safety & Scope
- Covers the direct target (`G17P` A18 Pro `J700`) plus `G16G` (M4 `J713`) and `G17S` (M5 Pro `K114s`) with zero system driver modifications and zero reboots (honors `K114s` kernel-trial freeze).
- Downloaded overlay kit removed immediately after verification; speakers silent, panels untouched.
