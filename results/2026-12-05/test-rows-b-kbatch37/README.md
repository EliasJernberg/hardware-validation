# 20261205-test-rows-b-batch37 (`7.3.0-trb-b37`)

- **What**: 3-family bare-metal guarded one-shot kernel verification of `k-batch37` (`7.3.0-trb-b37`, merged HEAD `f2bc127fb7fe30ce0267085143ca66136c81a33e` atop `aurora/main` `d9a453c8f11dc93ab343cb532a2da45ae08446f4`) on `j700` (`T8140` / `mt7932-fullmac`), `j616s` (`T6040` / `brcmfmac` BCM4388/6), and `j713` (`T8132` / `brcmfmac` BCM4388/6), all Fedora 45, silent speakers, `stage2=1.0.0b19`.
- **Included PR (exact head, 6/6 blobs)**:
  - `aurora-silicon/linux#4614` (`224101b7ae50`) — `wifi, arm64: fix iftype_data, endian, mask truncation, and macro expansion`
- **How captured**: `run_b37.sh` with `test_batch37_targeted.sh` (`iw dev` / `iw link` / `iw list` HE/EHT/VHT capability parsing + live 5 GHz Wi-Fi association on both `mt7932-fullmac` and `brcmfmac`, `gpubench-vk` `render.light` + `compute.edge` CRC `27c79e6d`, 2x RTC `s2idle`, `journalctl -b -k -p err`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#4614`, `aurora-silicon/hardware-validation`.
- **tainted**: no
