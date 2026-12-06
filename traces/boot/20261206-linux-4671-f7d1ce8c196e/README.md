# linux#4671 (`f7d1ce8c196ebf984e375f4a7dc9a0ed508940b2`) exact-head `j616s` guarded DTB-only row

- **PR**: `aurora-silicon/linux#4671` (`arm64: dts: apple: align T8132 GPU mem, T604x sleep/mux, T6021 wake, and T8142 ATC3 PD`)
- **Exact head**: `f7d1ce8c196ebf984e375f4a7dc9a0ed508940b2`
- **DTB**: `t6040-j616s.dtb` SHA-256 `7f340c3fe2ef21d0b101861e67829170ee478164711c88e155356944e76bfa0e` (changed vs base `3f9ba94bbe0f` `7305c04914d9`: adds `apple,sleep-host-stop;` on DCP)
- **Tainted**: no (our own bare-metal guarded one-shot DTB boot + `rtc1` `s2idle` validation)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`NOKERN=1` one-shot `m1n1/trbtry.bin` candidate `fb92b5e8`, `boot_id=f440ce8c-b885-40e2-a761-8c856f8d3fd0`, kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `stage2=1.0.0b19`, `SELINUX=Enforcing`, `FAILED_UNITS=0`, Wi-Fi `wld0` connected, `accel0`, `/dev/dri/{card1,card2,renderD128}`, `TYPEC_PORTS=6`, `rtcwake -d rtc1 -m freeze -s 8` PASS `success=0->1 fail=0->0 boot_id_same=yes`, `FAULT_COUNT_PRE=0`, `FAULT_COUNT_POST=0`; restored cleanly to saved default `boot_id=27f40bbc`, `trial=none`, `marker=none`, `m1n1/boot-ctxr.bin=45cddf8d37057dd5`).
