# Linux #4889 on J516s

- Revision: `2057bd43300945ca868809f11fbc823374b4b4a5` on Linux base `5afe919c8cc7`; reported kernel `7.3.0-m3fix+`.
- Target: J516s, M3 Pro, T6030.
- Result: The author reported clean boot, zero boot faults or oopses, and native spi-apple-qspi KUnit results of four passed, zero failed and one CONFIG_LOCKDEP skip. The capability match-table case passed.
- Scope: This records boot and the match table on T6030. It does not qualify T6031 hardware or QSPI transfers.
- Source: https://github.com/aurora-silicon/linux/pull/4889
