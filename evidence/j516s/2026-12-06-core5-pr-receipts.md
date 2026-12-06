# J516s (M3 Pro, T6030) — Core5 Linux PR Receipts (2026-12-06)

- **Machine:** Apple MacBook Pro 16-inch M3 Pro (`J516s`, `Mac15,7`, `T6030`, G15S B1), Arch Linux ARM `aarch64`, 16 KiB pages
- **Trial kernel:** `7.3.0-m3-core5+` (`origin/main` `40b59f26457e187aea440d4830d6b175dbf146b3` + combined merge `c23c2e1e64d5a3682f7de5155ad96ae80e928f1f`), `boot_id=ca540cb0-6bf9-473c-87d5-2f09c1169303`
- **Stage 2 (one-shot `aura-try`):** `aura origin/main` `808615431` + fresh `t6030-j516s.dtb` (stock `/boot/efi/m1n1/boot.bin` untouched)
- **VDM reset route verified pre-trial and pre-sleep:** `aurora-j714s` (`m5-linux`) port `2-0c` (`USB-C Right`), partner `0x73122087`

## Verified Exact-Head PRs

| PR | Exact Head | Verified File Blobs | On-Target 16K KUnit | Live J516s Hardware Smoke | Receipt |
|---|---|---|---|---|---|
| `linux#4783` | `e9368bb93261dafe17123edb197b217162ff4d2b` | `crypto_shim.c` (`09f061d1`), `crypto_shim_test.c` (`520f7a6b`) | `apple_sep_crypto_shim` 11/11, `apple_sep_ioctl` 8/8, `apple_sep_bio_shim` 2/2 (0 fail) | `apple_sep 29e400000.sep` bound (`T6030`, 12 endpoints, key store open, xART 170/12/0); `/dev/hwrng` live read OK pre- and post-`s2idle` | https://github.com/aurora-silicon/linux/pull/4783#issuecomment-7456814434 |
| `linux#4791` | `46ca9aed7b396003a7f8d8d80a4be7ef821361b2` | `apple-prores-drv.c` (`ba2c4ce2`), `apple-prores-test.c` (`dd95bddb`), `apple-prores.h` (`8a38a3f6`) | `apple-prores` 47/47 (0 fail, incl. watchdog/suspend tests) | `30d000000.video-codec` (`id 0x30014`, `/dev/video10`+`/dev/video11`): 4x 1080p NV16 ProRes profile-2 HW encode pre-sleep (1244.0 fps), post-`s2idle` (1604.3 fps), and post-unbind/rebind (1347.8 fps) with identical valid `icpf` sizes and `runtime_status=suspended`; 2x pre-sleep + 1x post-wake unbind/rebind clean, 0 dmesg warnings | https://github.com/aurora-silicon/linux/pull/4791#issuecomment-7456858918 |
| `linux#4770` | `48e541a3e3d9835b51d215d8bc0bf25ff65a1347` | `apple_soc_edac.c` (`835e5c4c`), `apple_soc_edac-test.c` (`a9b77121`) | `apple-soc-edac` 41/41 (0 fail, incl. wake-latched resume + teardown tests) | `apple_soc_edac.ko` loaded cleanly across `s2idle` (0 warnings); note `apple_soc_edac_of_match` has no `apple,t6030-*` entry yet (`apple,wake-latched-sources` currently wired on `t8112`) | https://github.com/aurora-silicon/linux/pull/4770#issuecomment-7456814594 |
| `linux#4781` | `d71ba4b315e5650a3891d37c6c19526a020d9a71` | `cec.c` (`d6bc1dfe`), `cec_adap_test.c` (`24c31cbb`) | `apple-dcp-cec-adap` 13/13, `apple-dcp-cec` 7/7 (0 fail) | `appledrm` loaded cleanly across `s2idle` (0 warnings); external HDMI `dcpext` inactive without `aura#636` / attached HDMI display (no live `/dev/cec0` node) | https://github.com/aurora-silicon/linux/pull/4781#issuecomment-7456814753 |
| `linux#4789` | `eb23337832098caec65c065798f23f64e0812543` | `audio.c` (`99fbcd1e`), `audio-card-test.c` (`449f9cc7`), `audio-link-test.c` (`8c6dac8f`) | `apple-dcpaud-release-link` 24/24, `apple-dcpaud-card` 3/3, plus 70/70 related audio suites (0 fail) | `dcp-dp-audio` bound both `audio-controller-1` and `audio-controller-2`; clean unbind/rebind cycles passed both pre-sleep and post-`s2idle` with 0 `void_work`/UAF/Oops warnings (internal speakers untouched) | https://github.com/aurora-silicon/linux/pull/4789#issuecomment-7456814952 |

## Stock Return Verification

- All temporary trial files (`/boot/efi/aura-try`, `/boot/efi/m1n1/boot-m3-core5.bin`, `/boot/test/*m3-core5*`, `/lib/modules/7.3.0-m3-core5+`, `/var/tmp/*core5*`, GRUB `M3-CORE5` stanza, temporary git branches on `m3`, and `/tmp/aura-m3-core5-wt` on Mini) removed.
- Rebooted `m3` back to stock `7.3.0-f3822` (`boot_id=bf32a635-c017-409a-beab-772445f65617`):
  - `/boot/efi/m1n1/boot.bin` sha256: `efab68fa0457a177220d75ba50aa92bc6d93bbd757a0e42ff8c2332ec92f9fe7` (`Aura 1.0.0b17-g683a128b / U-Boot 2026.07-g91409c2870a5`)
  - `plasmalogin`: `active`, `wld0`: `UP`, `eDP-1`: `connected`, `grubenv`: empty
