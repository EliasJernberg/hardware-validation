# Linux #4687 (Input: apple_z2) exact-head guarded one-shot on J713 (M4 Air, T8132)

Guarded one-shot kernel trial `7.3.0+` (`d1cb8d1ace2f1d5bff64fd8413f21dd71a7d46f4`, `cloud-build` run `https://github.com/aurora-silicon/cloud-build/actions/runs/47613554810`, `vmlinuz-7.3.0+` SHA-256 `4da10aeda1facee313834091df3e9e5915a98376dd92c3c12a1196c15f345d2f`) on `j713` (Apple MacBook Air 13" M4, `T8132`, Aura Stage 2 `1.0.0b19`, speakers silent). Verified `drivers/input/touchscreen/apple_z2.c` is 0 diff bytes and exact git blob SHA match against PR `#4687` exact head `4048797a9e96a9b9e4f4ed9f991b10c28615bdda`.

- **Boot & module verification**: Booted `7.3.0+` (`boot_id=4eaf9e4a`, 41s) via one-shot `aura/trbtry.bin` (`313a36ee`, `aura/stage2.bin` unchanged `2e2a7221`). `modinfo apple_z2` confirmed `/lib/modules/7.3.0+/kernel/drivers/input/touchscreen/apple_z2.ko` (`vermagic: 7.3.0+ SMP preempt mod_unload aarch64`); clean `modprobe apple_z2` -> `rmmod apple_z2` -> `modprobe apple_z2` cycle completed with zero errors/Oops. (Preservation & module lifecycle row: `j713` lacks physical Touch Bar hardware.)
- **Subsystems & GPU**: DRM `card1` (`display-subsystem`, `eDP-1` + `DP-1..4`) and `card2` (`302600000.gpu`, `renderD128`) active; Borealis `gpubench-vk --test compute.light` (`70.6k` submits `status=ok`), `SELinux=Enforcing`, `FAILED_UNITS=0`.
- **Clean restore & unstage**: Returned to saved default `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (`boot_id=e0a007f4`, 41s), unstaged `7.3.0+` (`next_entry=empty`, `SELinux=Enforcing`, `FAILED_UNITS=0`, `/boot` `551M` free).

Local traces: `traces/kernel/20261206-test-rows-b-kbatch43-j713/` (`tainted: no`).
