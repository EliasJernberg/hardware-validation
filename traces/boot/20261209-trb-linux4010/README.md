# 20261209-trb-linux4010

- **What it is:** Exact-head 11-board `t6050-*.dtb` compilation and byte-identity / semantic diff verification for `aurora-silicon/linux#4010` (`arm64: dts: apple: t6050-j716s: add the left-front port's DP tunnel clocks`, exact head `8e193b6146d92dbd097dcc61cdcf2bdbd03482c2` vs parent `d60e179b9bf32263acd5fc8124aec7614c71e3d4`).
- **How it was captured:** Compiled all 11 `t6050-*.dts` board trees with `cpp` + `DTC v1.8.1` at base `d60e179b9bf32263acd5fc8124aec7614c71e3d4` and head `8e193b6146d92dbd097dcc61cdcf2bdbd03482c2`: 10/11 non-target `t6050-*.dtb` blobs (`j714c`, `j714s`, `j716c`, `j775c`, `j775d`, `j873s`, `k114c`, `k114s`, `k116c`, `k116s`) are **0-byte identical**; only `t6050-j716s.dtb` changed (`a6afd5debc2c -> 419b583ecf94`), with exact symbolic diff adding `dpin0..3` interrupts (`0x663/0x664/0x669/0x66a`), `dp0..3` power domains (`ps_atc1_common_dp_0..3` `disabled -> okay`), and `dp-clock-source` reg `<0x2 0x80000058 0x0 0x10>`. Scope: DTB build/diff only; live `J716s` Thunderbolt dock display verification remains separate.
- **Who uses it:** `aurora-silicon/linux#4010`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
