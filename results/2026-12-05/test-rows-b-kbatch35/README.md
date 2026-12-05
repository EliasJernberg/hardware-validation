# 20261205-test-rows-b-batch35 (`7.3.0-trb-b35`)

- **What**: 3-family bare-metal guarded one-shot kernel verification of `k-batch35` (`7.3.0-trb-b35`, merged HEAD `000dece9e82ab741561f1a6130bfa41958ee49c7` atop `aurora/main` `c3a7dae640871bf000c5d0133c3e18ddec81ef27`) on `j700` (`T8140` / `G17P B1`, primary G17 target), `j616s` (`T6040` / `G16S B1`), and `j713` (`T8132` / `G16G B0`), all Fedora 45, silent speakers, `stage2=1.0.0b19`.
- **Included PRs (exact heads)**:
  - `aurora-silicon/linux#3701` (`b6ad82398efd66fcfb99cdd6736876970a25c22c`) — `drm/asahi: g17: install a submission's outputs only once it is queued`
  - `aurora-silicon/linux#4605` (`c3b37294c65fb389f4638f024e7c6d86cfd9aee3`) — `pmdomain: core, apple: fix genpd deferred-probe livelock`
  - `aurora-silicon/linux#4606` (`27804ccde91bb40ee39b166968c67d7c6a49510e`) — `arm64: dts: apple: fix t602x/t6031 OPP names and display-subsystem node`
  - (`#4607` was included at earlier head `26064056f078` before moving to `a5f6725fad07`; NOT receipted from this batch — re-included at exact head `a5f6725fad07` in `k-batch36`.)
- **How captured**: `run_b35.sh` (`j616s`) + `run_b35_j700_j713.sh` (`j700`, `j713`) with `test_batch35_targeted.sh` (`gpubench-vk` light/heavy/compute + 6-way concurrent mixed compute/render `CRC 3/3` + `25/25` rapid submit churn, `pm_genpd_summary` + `devices_deferred=0` + `apple-dart` count, 2x RTC `s2idle`, `journalctl -b -k -p err`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#{3701,4605,4606}`, `aurora-silicon/hardware-validation`.
- **tainted**: no
