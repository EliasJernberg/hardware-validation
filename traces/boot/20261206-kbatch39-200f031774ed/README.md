# k-batch39 (`200f031774ed40b49e3a987f30feba1eb0dcdcda`) 2-family bare-metal guarded 1-shot validation

- **Cloud build**: `aurora-silicon/cloud-build` run `47588482631` (`ubuntu-24.04-arm`, `aurora_defconfig asahi.config`, `Image-7.3.0+.gz` SHA-256 `2ec2d4f787fdb44a60e762a63c6d05c1f55f0c2acb32a98eeb969f7b4da81935`)
- **Integration commit**: `200f031774ed40b49e3a987f30feba1eb0dcdcda` on `aurora/main` `b1b69f407ded1716d6f021c15b004265b7e345d6` (100% byte-identical git blobs verified in `k-batch39-manifest.txt` for `#4618` `1ebb47d63118`, `#4626` `6d45a72c3ca1`, `#4632` `60230d1e6f56`, `#4637` `abece5d100b1`, plus already-merged `#4619`/`#4627`/`#4630`/`#4634`/`#4635`)
- **Tainted**: no (our own bare-metal boot, sysfs, IRQ, display, and s2idle traces)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040`)**: PASS (`j616s-probe.log`, guarded `aura-try` `m1n1/trbtry.bin` `b5a6d6f5` with `k-batch39` `t6040-j616s.dtb` `7305c04914d9a298`, `uname -r=7.3.0+`, `boot_id=1793bcc6-6cf3-45c1-ba0a-07d798f88f2c`, `SELINUX=Enforcing`, `FAILED_UNITS=0`, 0 kernel warnings/errors/oops):
  - `#4637` (`macsmc-power`): `macsmc-power.ko` (`7.3.0+`), `macsmc-ac online=1 uW=5426839`, `macsmc-battery status=Full cap=100 uV=13041000`.
  - `#4632` (`apple-piodma`): `410030000.dma` & `411030000.dma` bound to `apple_piodma`, `card2-eDP-1` connected & enabled, clean DCP handoff.
  - `#4618` (`dockchannel`): `514b28000.input` bound to `dockchannel_hid` (`514b14000.fifo`), 6 HID devices, 6x CapsLock LED bidirectional roundtrips advancing `apple-dockchannel-rx` IRQ (+12).
  - `#4626` (`apple_z2`): `apple_z2.ko` (`7.3.0+`) built/packaged, zero regression.
  - Clean restore to `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `LEFTOVER_VMLINUZ=0`, `MARKER=none` (`j616s-restore-prune.log`).
- **`j700` (MacBook Neo, A18 Pro `T8140`)**: PASS (`j700-probe.log`, guarded `aura-try` `m1n1/trbtry.bin` `50a3a5ce` with `k-batch39` `t8140-j700.dtb` `822e93b891e81f0c`, `uname -r=7.3.0+`, `boot_id=27840604-567b-419c-b46c-4b1d5e7a708e`, `SELINUX=Enforcing`, `FAILED_UNITS=0`, **2/2 silent `s2idle` PASS (`rc=0`, `success=2 fail=0`, `boot_id` unchanged)**, 0 kernel warnings/errors/oops):
  - `#4637` (`macsmc-power`): `macsmc-power.ko` (`7.3.0+`), `macsmc-ac online=1 uW=31417064`, `macsmc-battery status=Charging cap=54 uV=4053000 uA=5976000 uW=24192000`, clean readback post-2x-s2idle (`cap=54 uV=4068000`).
  - `#4632` (`apple-piodma`): `390030000.piodma`, `416e00000.dcp:piodma`, `412e00000.dcp:piodma` probed; both `card1-DP-1` and `card1-eDP-1` connected & enabled before and after 2x `s2idle`.
  - `#4618` (`dockchannel`): `314b30000.input` bound to `dockchannel_hid` (`314b14000.fifo`), `apple-dockchannel-rx` IRQ advanced across 2x `s2idle` (`8->10`), 0 errors.
  - `#4626` (`apple_z2`): `apple_z2.ko` (`7.3.0+`) built/packaged, zero regression across boot + 2x `s2idle`.
  - Clean restore to `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `LEFTOVER_VMLINUZ=0`, `MARKER=none` (`j700-restore-prune.log`).
