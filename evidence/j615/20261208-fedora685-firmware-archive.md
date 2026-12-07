# Fedora #685 firmware archive selection on J615

The contributor tested exact head `2f38a59b63cc11405e49cc49cee3180dcebaf319` on J615 (T8122) using Fedora aarch64 and kernel `7.3.0-aurora-gxb8`. A read-only check found the existing firmware archive under `asahi/` on the live EFI System Partition, and the new resolver selected that directory. The machine reported zero failed units.

All 11 firmware refresh unit tests passed natively, covering preference for an archive under `aurora/`, legacy fallback, absent archives, and secure-boot pin refusal. The live check exercised the legacy archive path. Archive extraction, ESP writes, and an installed package upgrade were outside the live run.

[Exact-head J615 hardware result](https://github.com/aurora-silicon/fedora-aurora/pull/685#issuecomment-7489751582)
