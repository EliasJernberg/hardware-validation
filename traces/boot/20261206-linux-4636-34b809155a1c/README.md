# linux#4636 (`34b809155a1c3a0755752faa3951c9e45fcc1d56`) 2-family exact-head DTB validation

- **PR**: `aurora-silicon/linux#4636` (`arm64: dts: apple: align T6022/T8132 external DCP, T6040 DART power domains, and T8142 dcpext0_dart`)
- **Exact head**: `34b809155a1c3a0755752faa3951c9e45fcc1d56` (base `f13e38dc28df90b2e2a99468fdd7acd94990e415`)
- **Build method**: Exact-head DTBs compiled via `cpp + dtc` from `34b809155a1c` (`dtb-diff.log`), booted via guarded `aura-try` (`NOKERN=1`, `m1n1/trbtry.bin`) on production `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`
- **Tainted**: no (our own DTB compile-diff and bare-metal boot traces)
- **Lane**: `TEST-ROWS-B`

## Results
- **DTB compile-diff (`dtb-diff.log`)**: `t6040-j616s.dtb` (`7305c04914d9a298`) and `t6040-j614s.dtb` (`747c4dcffd64f94d`) byte-identical to base (hoisting T6040 DART power domains into `t6040-peripherals.dtsi` preserves shipping T6040 boards); `t8132-j623.dtb`, `t8132-j624.dtb`, and `t8142-j704.dtb` updated cleanly; `t8140-j700.dtb` (`822e93b891e81f0c`) byte-identical.
- **`j616s` (M4 Pro `T6040`)**: PASS (`j616s-probe.log`, `aura-try m1n1/trbtry.bin b5a6d6f5`, `t6040-j616s.dtb 7305c04914d9a298`, `boot_id=6f569a53-564f-40b2-87f0-1abe638787d7`, all 34 `apple-dart` IOMMUs bound, `card2-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).
- **`j700` (A18 Pro `T8140`)**: PASS (`j700-probe.log`, `aura-try m1n1/trbtry.bin 50a3a5ce`, `t8140-j700.dtb 822e93b891e81f0c`, `boot_id=c790d450-3eb2-4c09-baa0-3d05b9ba551a`, `card1-DP-1` + `card1-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).
