# 20261205-test-rows-b-batch38 (`7.3.0-trb-b38`)

- **What**: 2-family bare-metal guarded one-shot kernel verification of `k-batch38` (`7.3.0-trb-b38`, merged HEAD `3f2d62cde0df71803fbf790eb1345bd01d72e2b9` atop `aurora/main` `682827e6296389c7b7611be73e5e9183bdf0e79e`) on `j616s` (`T6040` / `G16S B1`) and `j700` (`T8140` / `G17P B1`), Fedora 45, silent speakers, `stage2=1.0.0b19`.
- **Included PRs (exact heads, 100% exact blobs)**:
  - `aurora-silicon/linux#4617` (`9718e5f20740cd79627ee63817dca9264dc1616d`, 2/2 blobs) — `i2c: pasemi: handle zero-length transfers and enforce 255-byte read limit`
  - `aurora-silicon/linux#4613` (`97ce460d95d1f2f45ade76b5d9e94589f69563f1`, 7/7 blobs) — `arm64: dts: apple: wire T6041 APCIE DART power domains and drop unused dcpext bus cells`
- **How captured**: `run_b38.sh` with `test_batch38_targeted.sh` (live PA Semi SMBus adapters & I2C client enumeration, `apple-dart` count + `devices_deferred=0`, `gpubench-vk` `render.light` + `compute.edge` CRC `27c79e6d`, 2x RTC `s2idle`, `journalctl -b -k -p err`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#{4617,4613}`, `aurora-silicon/hardware-validation`.
- **tainted**: no
