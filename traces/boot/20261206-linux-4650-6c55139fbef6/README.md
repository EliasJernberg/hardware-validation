# linux#4650 (`6c55139fbef678779ca7799e71e39e3107c2966c`) 2-family exact-head DTB validation

- **PR**: `aurora-silicon/linux#4650` (`arm64: dts: apple: align T6022 dcpext2/3, T8122 DCP/MTP, and T6041 DCP sleep wiring`)
- **Exact head**: `6c55139fbef678779ca7799e71e39e3107c2966c` (base `731e7f5cd536cd748c0a463df903f44593b3af86`)
- **Build method**: Exact-head DTBs compiled via `cpp + dtc` (`dtb-diff.log`), booted via guarded `aura-try` (`NOKERN=1`, `m1n1/trbtry.bin`) on production `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`
- **Tainted**: no (our own DTB compile-diff and bare-metal boot traces)
- **Lane**: `TEST-ROWS-B`

## Results
- **DTB compile-diff (`dtb-diff.log`)**: `t6040-j616s.dtb`, `t8140-j700.dtb`, `t8132-j713.dtb`, `t8142-j704.dtb`, and `t8142-j813.dtb` byte-identical to base; `t6041-j575c.dtb` and `t8122-j615.dtb` compiled cleanly with expected diffs.
- **`j700` (A18 Pro `T8140`)**: PASS (`j700-probe.log`, `aura-try m1n1/trbtry.bin 50a3a5ce`, `t8140-j700.dtb 822e93b891e81f0c`, `boot_id=b7dd17be-c534-468d-b123-71aedcf2c9cf`, `card1-DP-1` + `card1-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).
- **`j616s` (M4 Pro `T6040`)**: PASS (`j616s-probe.log`, `aura-try m1n1/trbtry.bin b5a6d6f5`, `t6040-j616s.dtb 7305c04914d9a298`, `boot_id=ec6cc85d-b03d-4673-9132-9f28039bd6dd`, `card2-eDP-1` enabled, `SELINUX=Enforcing`, `FAILED_UNITS=0`, `BAD_DMESG_COUNT=0`, clean restore `MARKER=none`).

## Coverage scope

The booted J700 and J616s DTBs are byte-identical to base. These boot results cover preservation on those two models. The run did not exercise changed display or MTP wiring on an affected board.
