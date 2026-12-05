# 20261205-test-rows-b-dtb4615 (`linux#4615` `f024da5a2fb8`, `NOKERN=1` DTB-only)

- **What**: Exact-head bare-metal guarded one-shot `NOKERN=1` DTB-only verification of `aurora-silicon/linux#4615` (`f024da5a2fb861787db7231ba3c7429077600a7c`, `arm64: dts: apple: fix T600x/T602x PCIe-C, J475c dcpext, and DCP addr/size cells`, directly touching `t8132-dcp.dtsi` + `t8132-j713-j715.dtsi`) on `j713` (`T8132` / MBA 13" M4, Fedora 45, stock `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`, `stage2=1.0.0b19`, silent).
- **Compiled DTB**: `t8132-j713.dtb` SHA256 `0cc2d7089f5adc308ca47b4ff2345ee9bc45fc4f5552733056424a49d9707364`.
- **How captured**: `run_dtb4615_j713.sh` verified live `/proc/device-tree/soc/dcp*` (`#address-cells=ABSENT`, `#size-cells=ABSENT` on all 3 DCP nodes), `card1-eDP-1` (`enabled` `2560x1664`), `gdm=active` (`gnome_shell=2`), `gpubench-vk` `render.light` d1/d4 + `compute.edge` d4 (CRC `27c79e6d` valid), `2/2` `rtc1` `s2idle`, clean restore (`51c71374`).
- **Who uses it**: `TEST-ROWS-B`, `aurora-silicon/linux#4615`, `aurora-silicon/hardware-validation`.
- **tainted**: no
