# linux#4638 (`edf1456060682ea70df6b878c701bfecb12c360e`) 2-family exact-head DTB validation

- **PR**: `aurora-silicon/linux#4638` (arm64: dts: apple: align T6021/T6001 external DCP, T6041 disp0 clock, and T8142 AOP/DART wiring)
- **Exact head**: `edf1456060682ea70df6b878c701bfecb12c360e`
- **Build method**: Exact-head DTBs compiled via `cpp + dtc` (`dtb-diff.log`), booted via guarded `aura-try` (`NOKERN=1`, `m1n1/trbtry.bin`) on production `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`
- **Tainted**: no (our own DTB compile-diff and bare-metal boot traces)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (A18 Pro `T8140`)**: PASS (`j700-probe.log`, `aura-try m1n1/trbtry.bin 50a3a5ce`, `t8140-j700.dtb 822e93b891e81f0c`, `boot_id=0942016e-6b3e-46c2-8222-1624e42949ea`, `card1-DP-1` + `card1-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).
- **`j616s` (M4 Pro `T6040`)**: PASS (`j616s-probe.log`, `aura-try m1n1/trbtry.bin b5a6d6f5`, `t6040-j616s.dtb 7305c04914d9a298`, `boot_id=6e982c4b-08e0-4690-b1d4-23bd140a1c4b`, `card2-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).
