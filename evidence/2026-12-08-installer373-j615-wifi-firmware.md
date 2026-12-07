# Installer #373 J615 Wi-Fi firmware archive lookup

The reporter tested Installer head `bef3780212f3e3692e49519bf5029006898dba11` on J615 (T8122) with Fedora aarch64 and kernel `7.3.0-aurora-gxb8`. A read-only lookup selected the existing `asahi/all_firmware.tar.gz` archive on an ESP that also had the Aurora Stage 2 directory. Both native tests passed, covering preferred-path fallback and the update dry-run and rollback. No failed services were reported.

The live result covers archive discovery. No firmware update was applied.

[Exact-head J615 result](https://github.com/aurora-silicon/aurora-installer/pull/373#issuecomment-7489750590)
