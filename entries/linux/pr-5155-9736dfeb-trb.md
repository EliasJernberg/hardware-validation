# aurora-silicon/linux#5155 — Exact-Head 2nd-Family Single-PR Bare-Metal Kernel Verification (`J713`)

- **PR:** https://github.com/aurora-silicon/linux/pull/5155
- **Exact head:** `9736dfebc4c1c6b81041b5cdf56680b3ff5e3fe8`
- **Build:** single-PR `cloud-build` run `48069603317` (`kernelrelease=7.3.0+`, `vmlinuz-7.3.0+` SHA-256 `dee070b6ba2056957f45b4b0da1bf200c80313201ed283e9bbc12b17e1a2974c`, matched non-tether DTB `t8132-j713.dtb` SHA-256 `d2ba4707e0bb6161bf0878dbda648736cf837a7479a963d8ee648bcb80c29e63`, composed Stage 2 candidate `aed58d88b1a0e9fc`)
- **Date (UTC):** 2026-12-08T15:51:06Z
- **Lane:** `TEST-ROWS-B`
- **Tainted:** no

## Result (Guarded Matched-DTB 1-Shot Bare-Metal Trial — `J713`, MacBook Air 13" M4, `apple,t8132`)

- **Trial boot:** `boot_id=037ecd06-c431-491e-adca-ced55b4d500e`, `uname -r = 7.3.0+`, `aurora,trial = aura/trbtry.bin`, SELinux `Enforcing`.
- **DCP / HDCP / AFK health:** `DCP_HDCP_LINES=266`, `HDCP_REUSE_ERR=0` (zero `no reusable service slots`, zero oops/BUG/Call Trace).
- **GPU & Sleep/Wake:** `gpubench-vk` `compute.edge` CRC `27c79e6d` valid; `2x /dev/rtc1 s2idle` (`S2IDLE_1=OK`, `S2IDLE_2=OK`); post-wake `render.mdi` CRC `06f8412a` valid & Wi-Fi `wld0 UP`; `ERR_DELTA=0`.
- **Clean restore & unstage:** `boot_id=dc37eacb-b9df-4c97-8612-9e5394b201c4`, `RESTORED_UNAME=7.3.0-669c36d9743b-47910677095.1-aurora-edge`, `RESTORED_SELINUX=Enforcing`, `RESTORED_FAILED=0`, `RESTORED_MARKER=none`, `LEFT_730=0`.
- Complements `J516s` (`T6030`) bare-metal KUnit + 12-modeset HDMI stress for 2-family bare-metal coverage.
- **Local trace archive:** `traces/kernel/20261209-trb-cb5155-j713/` (`tainted: no`).
