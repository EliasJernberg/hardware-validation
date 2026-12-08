# Linux Integration Batch `trb-kbatch56` (`6d575fa03944`) — 2-Family Guarded Own-DTB 1-Shot Verification (`J713` + `J700`)

- **Date:** 2026-12-08
- **Repository:** `aurora-silicon/linux`
- **Base:** `origin/main` `f91263897c109bd74d5c1aef5be044f4f2a06388`
- **Batch Commit:** `6d575fa03944e73858a806229f56ed0971259d87`
- **Cloud Build:** `https://github.com/aurora-silicon/cloud-build/actions/runs/47981240742` (`ubuntu-24.04-arm`, `aurora_defconfig` + `asahi.config`, `kernelrelease=7.3.0+`)
- **Artifact SHA-256:**
  - `vmlinuz-7.3.0+`: `50c4bd7599bd576813a5749915633ad300765657faff53c253bc425ccba09a21`
  - `t8132-j713.dtb`: `ee25f9387c6f98d97a0b4babfbe598a199bbf39bca49423266612e1e04478520`
  - `t8140-j700.dtb`: `bc4d847303d51eb4aa29ecd32b60b15de74a0ca3c3b98a1a5a0ffeb70f22a6da`
- **Tainted:** no

## PRs Covered (File-Disjoint, 100% 3-Way Blob-Identical to Solo Merges on `f91263897c10`)

| PR | Exact Head SHA | Files | Scope | Result |
| --- | --- | --- | --- | --- |
| `aurora-silicon/linux#5099` | `0fe524768b6e9b6726ad707ba4b6a8832e3fb579` | `drivers/gpu/drm/apple/dcp-firmware-test.c`, `drivers/gpu/drm/apple/dcp_external_announce_test.c` | 2-family bare-metal boot/GPU/s2idle non-regression | **PASS** |
| `aurora-silicon/linux#5100` | `9bf4c39053a7b6698498dc0399d61b6cc577eddc` | `drivers/soc/apple/sleep-test.c`, `drivers/soc/apple/sleep.c` | 2-family bare-metal `apple-sleep` + `2x s2idle` (adds `T8132` 2nd family + `T8140` live `apple-sleep` probe) | **PASS** |
| `aurora-silicon/linux#5055` | `f2735f958b181d98154d958ebf90d0937bb0a576` | 7 files under `drivers/gpu/drm/asahi/m5/` | **2-family M4 (`T8132`) + A18 Pro (`T8140`) non-regression only** (does not exercise M5 `G17S` directly; M5 `K114s` kernel trials remain frozen) | **PASS (non-regression)** |

## Hardware Matrix

| Board | SoC / GPU | Guarded Trial Boot | GPU & Churn | `2x s2idle` | Post-Wake | Kernel Fault Delta | Clean Restore |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `J713` (MacBook Air 13-inch, M4) | `T8132` / `G16G B0` | `boot_id=63ba8171-7144-47f7-ae26-16bf79926c80`, `uname=7.3.0+`, `trial=aura/trbtry.bin` | `gpubench-vk` `render.mdi` d1/d4 CRC `06f8412a` valid, `compute.light` d1/d4 ok, `10x` MDI+compute churn PASS | `2x rtcwake -d /dev/rtc1 -m freeze -s 8` (`dt=10s`, `dt=10s`) PASS | `wld0:wifi:connected`, `render.mdi` CRC `06f8412a` valid | `0` (`pre=1`, `post=1`) | `boot_id=d3924448-c6fe-4b77-838b-a25307498f46`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `Enforcing`, `FAILED=0`, `MARKER=none`, `LEFT_730=0` |
| `J700` (MacBook Neo, A18 Pro) | `T8140` / `G17P B1` | `boot_id=8960c101-346f-4d78-94e6-5af872d1f45f`, `uname=7.3.0+`, `trial=m1n1/trbtry.bin` | `gpubench-vk` `render.mdi` d1/d4 CRC `06f8412a` valid, `compute.light` d1/d4 ok, `10x` MDI+compute churn PASS | `2x rtcwake -d /dev/rtc0 -m freeze -s 8` (`dt=9s`, `dt=9s`) PASS (`apple-sleep 300700000.sleep-controller: deep sleep is the default: boot object resumes 0`) | `neo-wifi0:wifi:connected`, `render.mdi` CRC `06f8412a` valid | `0` (`pre=1`, `post=1`) | `boot_id=b69b5c5c-1c5e-433f-95f0-7d4c922af86c`, `7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `Enforcing`, `FAILED=0`, `MARKER=none`, `LEFT_730=0` |

## Notes
- Built-in speakers remained silent throughout; display panels were never manually blanked; Stage 1 / 1TR / LocalPolicy / default boot configuration untouched.
- Temporary branch `cloud-build/6d575fa03944` and local downloaded kit/candidate directories were deleted immediately after restore verification.
