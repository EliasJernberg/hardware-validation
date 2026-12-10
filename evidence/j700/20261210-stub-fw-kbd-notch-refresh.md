# J700 (MacBook Neo): stub firmware, keyboard backlight, notch, refresh

Date: 2026-12-10 00:12Z. Neo on its default entry `j700-aurora`, kernel `7.3.0+ #4` (built 2026-12-06),
aura Stage 1 `1.0.0b8`, Stage 2 `1.0.0b20-gfaaeed17`, U-Boot 2026.07. Read only: the live ADT
(`/sys/firmware/apple/adt`) and live FDT (`/sys/firmware/fdt`) were copied off the Mac and read on another host.
Nothing was written to Neo.

ADT comparison sources: the live J700 ADT above, plus aurora-silicon/adt-collection `live/26.6.2/t8140-j700.txt`,
`extracted/27.2/t8140-j700.txt`, `extracted/27.3/t8140-j700.txt`, and for the siblings
`extracted/26.6.2/t8132-j713.txt`, `extracted/27.3/t8132-j713.txt`, `extracted/26.6.2/t8122-j613.txt`.
Only node and property names are compared here, never values.

## stub-272: still on the 26.6.2 stub

Live FDT `/chosen`:

```
asahi,system-fw-version: 26.6.2
asahi,os-fw-version:     26.6.2
asahi,iboot1-version:    mBoot-18000.161.10
asahi,iboot2-version:    mBoot-18000.161.10
```

Owner decision (Dj, 2026-12-09 21:55Z): Neo stays on the 26.6.2 stub. The system firmware goes to 27.2 later
through a native macOS Software Update, with Macintosh HD's boot object put back to stock first, while Dj is at
the Mac; the 27.2 stub follows. No DFU revive is planned. The route is the macos-update plan in
aurora-silicon/apfs#90.

## kbd-backlight: no keyboard backlight hardware

- J713 and J613 describe the keyboard backlight as `/arm-io/fpwm1/kbd-backlight` (26.6.2 and 27.3 ADTs; the
  kernel's `pwm-leds` `kbd_backlight` on `&fpwm1` comes from it).
- The J700 ADT has no `fpwm*` device node and no `kbd-backlight` node in any of the three firmware versions
  (live 26.6.2, 27.2, 27.3). Its only PWM device is `/arm-io/pwm` (`pwm,s5l8920x`) with no children.
- Live `/sys/class/leds` on Neo: only `input7::{capslock,compose,kana,numlock,scrolllock}` (max_brightness 1),
  no `*kbd_backlight*`.
- linux@main `t8140-j700.dts` enables `&fpwm0` only as a spare channel with no known consumer.

`kbd-backlight` lists only the Macs that have one (features.yml `boards:`), and J700 is not in it, so the board
shows it as not applicable. No status row is added.

## notch: no camera notch

- aura (and m1n1) hide a notch only when the ADT `/product` node has `partially-occluded-display`
  (`get_notchless_fb()` in `src/kboot.c`); the kernel then gets `apple,notch-height` on the DCP node.
- J613 and J713 `/product` have `partially-occluded-display`. J700 `/product` does not (live 26.6.2, 27.2, 27.3).
- Live FDT: the boot framebuffer is the full panel, 2408 x 1506 (`width 0x968`, `height 0x5e2`), and no
  `apple,notch-height` property is set anywhere.

`notch` lists only notched Macs, and J700 is not in it. No status row is added.

## refresh: fixed 60 Hz panel

boards.yml (Apple spec 126322): 13.0" 2408 x 1506 LCD, `refresh_max_hz: 60`, `promotion: false`. `refresh`
(ProMotion switching) lists only ProMotion Macs, and J700 is not in it. No status row is added.

Live userspace and kernel-log reads on Neo (2026-12-10 04:05Z, stock `7.3.0-41.fc44.aurora.aarch64`, boot `905bbcaf`):

- `/sys/class/drm/card2-eDP-1/status`: `connected`; `/sys/class/drm/card2-eDP-1/modes`: single mode `2408x1506`.
- `/sys/kernel/debug/dri/2/state` (`crtc-0` -> `connector[43]: eDP-1`): `mode: "2408x1506": 60 240000 2408 2416 2468 2476 1506 1566 1574 1616 0x48 0x5` (single 2408x1506 60 Hz mode).
- `dmesg` DCP probe: `apple-dcp 412e00000.dcp: panel ADT: parsed, panel node absent, dimensions 279x175 mm`; `dmesg | grep -ic "Detected display with notch"` = `0` (absent).
