# 20261205-test-rows-b-batch33 (`7.3.0-trb-b33`)

- **What**: 3-family bare-metal guarded one-shot kernel verification of `k-batch33` (`7.3.0-trb-b33`, merged HEAD `4d7e2f66db522a6868edcabe2eb79515080caa19` atop `aurora/main` `eb6a409156a6256b317bbccf8afbe67369dca7e6`) on `j616s` (`T6040` / `G16S B1`), `j713` (`T8132` / `G16G B0`), and `j700` (`T8140` / `G17P B1`), all Fedora 45, silent speakers, `stage2=1.0.0b19`.
- **Included PRs (exact heads)**:
  - `aurora-silicon/linux#4485` (`318e4bd3159dd97eb40a9b15067430bc5fb24ca6`) — G16 per-VM restart budget
  - `aurora-silicon/linux#4468` (`fb0e4e18c7cb29f361b40439654433256416c0d8`) — `apple-ave` auxiliary DMA fault propagation
  - `aurora-silicon/linux#4597` (`f7163ca6b2765cfdb5cb469bac326ec97732b372`) — G18 post-publication audit / rebind lock removal
  - `aurora-silicon/linux#4595` (`f99c7e271d0c7943c3585a61070147a06a7a3d17`) — G16 receipt-tail spin skip on non-recovery stats & pre-drained EP 0x20 wakes
  - `aurora-silicon/linux#4600` (`5165a61fb2b8e049c700fd3c2966d5447ec92d09`) — Revert fw27 XRGB/XBGR X-byte alpha (`XR24` primary planes restored)
  - `aurora-silicon/linux#4602` (`f9decd45387d06c7fe3019637fcb385e57674453`) — `t600x-j314-j316` dual-stream DP IN mux controls
  - `aurora-silicon/linux#4599` (`2cd159742dbdfdf8ab253379b8980af5a482e48a`, already merged)
- **How captured**: `run_b33.sh` (`j700`) + `run_b33_j616s_j713.sh` (`j616s`, `j713`) with `test_batch33_targeted.sh` (`gpubench-vk` light/heavy/compute + 3x concurrent GPU + 15/15 client churn, V4L2 `apple-ave`/`apple-ave-mctf`/`avd`, `modetest -M apple -p` XR24 primary-plane check + `gdm`/`gnome-shell`, 2x RTC `s2idle`, `journalctl -b -k -p err`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#{4485,4468,4597,4595,4600,4602}`, `aurora-silicon/hardware-validation`.
- **tainted**: no
