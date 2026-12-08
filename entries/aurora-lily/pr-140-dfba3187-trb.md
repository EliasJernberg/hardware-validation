# aurora-lily#140 (`dfba31877386`) — 3-Mac / 3-family (`K114s` G17S + `J700` G17P + `J713` G16G) Borealis DFlash2 PASS

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/140
- **Exact head:** `dfba318773868ed62b301939722b9033bd92eb15`
- **Binary:** Cross-built `cargo +1.97.1 test --target aarch64-unknown-linux-gnu --no-run --lib` against F45 sysroot (`lily140-v2-test` sha256 `5e41c17e92cf92bd4f983b21b5927bb32252c39e9a2a846516d68f23a1ebd82c`, zero reboots, built-in speakers silent).
- **K114s (`Apple M5 Pro`, `T6050`/`G17S`, `boot_id=7e960893`):** **PASS** — `dflash2` **8/8 PASS**, `qwen4exp::gguf` **17/17 PASS** (1 ignored), `qwen4exp::probe` **2/2 PASS** (1 ignored), `kernels::spec` **4/4 PASS**, `serve::tests` **58/58 PASS** (1 ignored), `DMESG_FAULTS=0->0 DELTA=0`.
- **J700 (`Apple A18 Pro`, `T8140`/`G17P B1`, `boot_id=30aa7bf4`):** **PASS** — `dflash2` **8/8 PASS**, `qwen4exp::gguf` **17/17 PASS** (1 ignored), `qwen4exp::probe` **2/2 PASS** (1 ignored), `kernels::spec` **4/4 PASS**, `serve::tests` **58/58 PASS** (1 ignored), `DMESG_FAULTS=1->1 DELTA=0`.
- **J713 (`Apple M4`, `T8132`/`G16G B0`, `boot_id=5a581088`):** **PASS** — `dflash2` **8/8 PASS**, `qwen4exp::gguf` **17/17 PASS** (1 ignored), `qwen4exp::probe` **2/2 PASS** (1 ignored), `kernels::spec` **4/4 PASS**, `serve::tests` **58/58 PASS** (1 ignored), `DMESG_FAULTS=1->1 DELTA=0`.
- **Local traces:** `/Volumes/AuroraS500/traces/gpu/20261208-test-rows-b-lily140-v2/` (`tainted: no`, 0 serials).
