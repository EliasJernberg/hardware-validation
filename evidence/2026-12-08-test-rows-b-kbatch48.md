# trb-kbatch48 exact-head 3-Mac guarded own-DTB 1-shot verification (J616s M4 Pro + J700 A18 Pro + J713 M4 Air)

- **Cloud build:** https://github.com/aurora-silicon/cloud-build/actions/runs/47845763667
- **Integration commit:** `ca86c96019a593bc6d2e5516228d24fe721fdf36` (base `aurora/main` `712a9b810880527d51320ea4a26788b64cbfe117`, kernel `7.3.0+`)
- **Artifacts:** `Image-7.3.0+.gz` sha256 `e60c44791cf231aa350bc0cac17daca642896ca5c71c34ebe2b08e2d803601d1`, `modules-7.3.0+.tar.zst` sha256 `d2807d04ead1ba606aa0fc57ef446a2d29c6c706049db88a06fdf22ce674430a`, `dtbs-7.3.0+.tar.zst` sha256 `2b2f0e5eae3d7d960871f2854024487bf3c5356174687303b0f74fdb6eea56ae`
- **PRs verified (100% exact 3-way blob matches):**
  - `aurora-silicon/linux#5004` (`e80cc2dc2c71ebb58230c9c01843bbd0a5c0a4d9`, 4/4 blobs): https://github.com/aurora-silicon/linux/pull/5004#issuecomment-7490430789
  - `aurora-silicon/linux#5025` (`b46428f4f3e60aed9e5ffbcc16a9797083357819`, 5/5 blobs): https://github.com/aurora-silicon/linux/pull/5025#issuecomment-7490431447
  - `aurora-silicon/linux#4995` (`2246242c6bac38d2304cbaea02496bf4807b4333`, 2/2 blobs): https://github.com/aurora-silicon/linux/pull/4995#issuecomment-7490432164

| Board | SoC / GPU | Matched DTB SHA-256 prefix | Trial Boot ID | Borealis GPU (`render.mdi` CRC `06f8412a`) | 2x PMU-RTC `s2idle` | Faults | Restored Saved |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `j616s` | `T6040` / `G16S B1` | `t6040-j616s.dtb` `568bc88efc394e07` | `91629086-f3f3-410c-9fe1-0b2f8eed051d` | PASS (`259.2 Gpix/s`, `78.1 Mdraws/s`, 10x churn) | PASS (`rtc1`, NVMe+Wi-Fi+GPU post-wake) | 0 | `84734bd0` (`bf767ee9`, Enforcing, 0 failed) |
| `j700` | `T8140` / `G17P B1` | `t8140-j700.dtb` `bc4d847303d51eb4` | `a232b9ac-d993-4ee3-a1ff-c0f2316e5fde` | PASS (`63.4 Gpix/s`, `65.3 Mdraws/s`, 10x churn) | PASS (`rtc0`, NVMe+Wi-Fi+GPU post-wake) | 0 | `f5f6446c` (`3ff1938a`, Enforcing, 0 failed) |
| `j713` | `T8132` / `G16G B0` | `t8132-j713.dtb` `c597a63bd2d049d5` | `59e7719b-ec12-49b8-9ef5-f37f48bf28f5` | PASS (`100.3 Gpix/s`, `34.5 Mdraws/s`, 10x churn) | N/A (GPU/EDID pass) | 0 | `84734bd0` (`2ebe4152`, Enforcing, 0 failed) |
