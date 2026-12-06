# linux#4644 (`e6870d3d7eb85b0649072bfb3c2411cce7de808a`) 2-family exact-head DTB validation

- **PR**: `aurora-silicon/linux#4644` (arm64: dts: apple: align T6040 ATC3 PMGR, T8132 dcpext0 PHYs, and T8142 external DCP wiring)
- **Exact head**: `e6870d3d7eb85b0649072bfb3c2411cce7de808a`
- **Build method**: Exact-head DTBs compiled via `cpp + dtc` (`dtb-diff.log`), booted via guarded `aura-try` (`NOKERN=1`, `m1n1/trbtry.bin`) on production `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`
- **Tainted**: no (our own DTB compile-diff and bare-metal boot traces)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (A18 Pro `T8140`)**: PASS (`j700-probe.log`, `aura-try m1n1/trbtry.bin 50a3a5ce`, `t8140-j700.dtb 822e93b891e81f0c`, `boot_id=cf1b56f0-5941-4fe9-82f8-24914013f814`, `card1-DP-1` + `card1-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).
- **`j616s` (M4 Pro `T6040`)**: PASS (`j616s-probe.log`, `aura-try m1n1/trbtry.bin b5a6d6f5`, `t6040-j616s.dtb 7305c04914d9a298`, `boot_id=6e982c4b-08e0-4690-b1d4-23bd140a1c4b`, `card2-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).

## Coverage scope

The candidate J700 and J616s DTBs were byte-identical to their base versions. Both boots are preservation controls. The run did not exercise the changed PMGR or display wiring on affected boards. The compile-diff separately verifies changed DTBs for J623, J624 and J813.
