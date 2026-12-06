# J700 (MacBook Neo, T8140 / G17P B1) — 2026-12-06 Linux #4814/#4803/#4804 & Mesa `aurora-wip` (`0add961fb49`) Verification

## 1. Linux `#4814` + `#4803` + `#4804` Combined Guarded Trial (Now Merged on `linux@main`)
- Kernel: `7.3.0-j700-pass4-de96e422` (`de96e422e3e9` = `origin/main` `50fdf603181c` + `#4814` `1df2f4511707` + `#4803` `6d0fc517c9dc` + `#4804` `6801a2903985`), exact blob match across all 13 touched files, runtime build-ID match (`kernel` `26499f1e626ade487c2fec5cc96747aba3edae94`, `aurora` `56cc092909298c6bbf4432853e965932877ab68e`, `boot_id=1544ae04-2119-43de-96e5-5ec29dc33ab7`).
- **`#4814` (T8140 H17P DCP Interchange & element geometry):**
  - Multi-compositor live KMS scanout on internal eDP `plane[35]` (`2408x1506`): **GNOME/Mutter** (`mutter 50.6`, `AR30`), **wlroots** (`cage 0.3.1` / `wlroots 0.20.2`, `XR24`), and **`kwin_wayland`** (`AR30` at boot, post-VT2 return, and post-`s2idle`).
  - `IN_FORMATS`: eDP `plane 35` advertises `DRM_FORMAT_MOD_APPLE_INTERCHANGE` (`0x0c00000000000003`) for all 11 formats (excluding `P230`); external `plane 45`/`51` stay linear-only.
  - Atomic flips: 5/5 linear (`XR24`, `AR24`, `AR30`, `NV12`, `P030`) and 5/5 zero-copy AVD `AX12` (`NV12` + Interchange, `640x368->1280x736`, `seq=1144..1148`, `14.11-15.00 ms`, `flips_err=0`) PASS.
- **`#4803` + `#4804` (`mt7932` Wi-Fi `data_lock` & scan/discovery state):**
  - `MT7932` (`14c3:7932`, `mt7932-fullmac`, PCIe MSI `IRQ 124`): gateway ping burst, 3x consecutive `nmcli dev wifi list --rescan yes` (`7/7/7` AP rows), 2x disconnect/reconnect (`+1575` IRQs), `s2idle` (`rtcwake -d /dev/rtc0 -m mem -s 10`), post-resume scan (`11` AP rows) + reconnect (`+440` IRQs).
- Faults & stock return: `0` DCP/IOMFB/DRM/AVD/`mt7932` warnings (`kfaults`: `GPU-side 0`, `driver warnings B 0`); cleanly returned to stock `7.3.0-41.fc44.aurora.aarch64` (`boot_id=78af0377-3678-4b19-b3b8-11d73e69ed0b`).

## 2. Zero-Reboot `mesa@aurora-wip` (`0add961fb49`) Vulkan / RT / GLES3 / GBM Interchange + Audio Verification
- Environment: Stock `7.3.0-41.fc44.aurora.aarch64` (`boot_id=78af0377-3678-4b19-b3b8-11d73e69ed0b`), zero reboot, zero GPUBench.
- Staged AArch64 Mesa `0add961fb49` overlay (`LD_DEBUG=libs` verified exact load):
  - `libvulkan_asahi.so` (`69578bab4105...`), `libgallium-26.3.0-devel.so` (`78c7b18ee272...`), `libEGL_mesa.so.0` (`a8594a38194e...`), `libgbm.so.1` (`203a0418ef07...`), `dri_gbm.so` (`6c3884d36815...`).
- **GBM `AGX_CAP_GEN9_INTERCHANGE` BO allocation:** `AR24`, `XR24`, `AR30` (`2408x1506`, `mod=0xc00000000000003`, `stride=9664`) — **3/3 PASS**.
- **Borealis Vulkan CTS (`deqp-vk`):** **1,166/1,166 PASS, 0 FAIL**
  - `dEQP-VK.api.descriptor_pool.*`: 6/6 PASS
  - `dEQP-VK.pipeline.monolithic.blend.format.r8g8b8a8_unorm.*`: 100/100 PASS
  - `dEQP-VK.draw.renderpass.basic_draw.draw.triangle_list.*`: 4/4 PASS
  - `dEQP-VK.ray_query.acceleration_structures.empty.*`: 540/540 PASS
  - `dEQP-VK.ray_query.builtin.*`: 516/516 PASS
- **Gallium Asahi GLES3 CTS (`deqp-gles3`):** **29/29 PASS, 0 FAIL**
  - `dEQP-GLES3.functional.draw.draw_elements.indices.*`: 8/8 PASS
  - `dEQP-GLES3.functional.fbo.color.blend.*`: 14/14 PASS
  - `dEQP-GLES3.functional.fbo.blit.rect.nearest_consistency_mag*`: 7/7 PASS
- **Audio:** `card 1: AppleJ700 [MacBook Neo J700]`, PipeWire `audio_effect.j700-convolver` + `effect_output.j700-mic` active, silent `pw-play` PASS.
- **Faults:** `kfaults`: `GPU-side 0`, `driver warnings B 0`.

## 3. Queued `linux@main` (`707327c4b7a5`) + `#4848` (`ffa147d05dce`) Combined Trial
- Kernel `7.3.0-j700-pass5-ffa147d0` (`Image`, 5928 signed modules with `CONFIG_DRM_APPLE_KUNIT_TEST=y`, `t8140-j700.dtb`, archive `a2b45c9cf65b3460bb14f7fafa4afdf4ba55c6a39773b2ac6d897d7a53730a50`) is built and offline-verified (`PASS`).
- Deferred booting Neo until M4 mini (`minihw`, Neo's VDM reset route) returns from RecoveryOS (`05ac:1905`) so every J700 trial maintains an active hardware reset route.
