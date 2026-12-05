# 20261205-test-rows-b-batch36 (`7.3.0-trb-b36`)

- **What**: 2-family bare-metal guarded one-shot kernel verification of `k-batch36` (`7.3.0-trb-b36`, merged HEAD `80c5986f04be2aef77dfa86c2ed8a629cedfe5bb` atop `aurora/main` `19eec4768e0588b418ad37a1c8fb7ee0f33ce335`) on `j713` (`T8132` / `G16G B0`, primary T8132 target for `#4607` `/display-subsystem` relocation + APCIE DART/Wi-Fi) and `j700` (`T8140` / `G17P B1`), Fedora 45, silent speakers, `stage2=1.0.0b19`.
- **Included OPEN PRs (exact heads)**:
  - `aurora-silicon/linux#4607` (`a5f6725fad07ea053505d691283a5f72094307ed`) — `arm64: dts: apple: fix APCIE DART power domains, die-1 AVD domain and unit addresses`
  - `aurora-silicon/linux#4610` (`74313980955b0ec0c6e18da76970dacff034e4f0`) — `apple: kunit: fix iomem casts, macro expansion, and stack frames`
  - `aurora-silicon/linux#4365` (`7a02897b3c9e`) — `arm64: dts: apple: t8142-j704: Wire nub-spmi0's interrupt and the PMU RTC`
  - (`#4603` & `#4611` also merged cleanly into `main`.)
- **How captured**: `run_b36.sh` with `test_batch36_targeted.sh` (`/proc/device-tree/display-subsystem` + `aliases/disp0`, `apple-dart` count, `devices_deferred=0`, Wi-Fi `wld0` UP, `card1-eDP-1` scanout, `gpubench-vk` light/heavy/compute CRC `27c79e6d`, `/dev/rtc*` + 2x RTC `s2idle`, `journalctl -b -k -p err`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#{4607,4610,4365}`, `aurora-silicon/hardware-validation`.
- **tainted**: no
