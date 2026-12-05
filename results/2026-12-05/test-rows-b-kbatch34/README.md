# 20261205-test-rows-b-batch34 (`7.3.0-trb-b34`)

- **What**: 3-family bare-metal guarded one-shot kernel verification of `k-batch34` (`7.3.0-trb-b34`, merged HEAD `cd7bb688275fe8e9e0e21a264449041629c5524c` atop `aurora/main` `9ee491af9d2782a319d0a4e55d2dda6cf9db8486`) on `j700` (`T8140` / `G17P B1`, primary G17 target), `j713` (`T8132` / `G16G B0`), and `j616s` (`T6040` / `G16S B1`), all Fedora 45, silent speakers, `stage2=1.0.0b19`.
- **Included PRs (exact heads)**:
  - `aurora-silicon/linux#4604` (`ec697fee21c2`) — `drm/asahi: g17: wake queue creators on QoS/render-ID release and avoid self-wake`
  - `aurora-silicon/linux#2236` (`e89ad368f4cf534e24477a25433169c2543d5606`) — `arm64: dts: apple: t8132-j773g: the headphone jack`
- **How captured**: `run_b34.sh` with `test_batch34_targeted.sh` (`gpubench-vk` light/heavy/compute + 6-way concurrent queue contention `3/3` compute CRC valid + `25/25` rapid queue create/destroy churn, `aplay -l`, 2x RTC `s2idle`, `journalctl -b -k -p err`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#{4604,2236}`, `aurora-silicon/hardware-validation`.
- **tainted**: no
