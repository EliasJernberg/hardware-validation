# ALARM #565 Plymouth prompt-state tests on ARM64 Macs

At exact ALARM head `7d19a7d8b6e955c4c51e40f54080d36d809ce146`, J316s (M1 Pro, T6000) and J616s (M4 Pro, T6040) each passed all 11 theme tests and 13 firstboot fixtures. Both used kernel `f5f6446c0265`, reported SELinux enforcing and zero failed units. The preceding theme failed the two new prompt-state assertions on both. The exact Plymouth script hash begins `4731589c30f5`. [J316s and J616s receipt](https://github.com/aurora-silicon/alarm-aurora/pull/565#issuecomment-7443631958).

The separate read-only run reported 11/11 tests on J473 (M2, T8112) and again 11/11 on J616s at the same ALARM revision. These are native ARM64 theme tests and fixture results. The attended ALARM LUKS unlock remains a separate test. [J473 and J616s receipt](https://github.com/aurora-silicon/alarm-aurora/pull/565#issuecomment-7443777811).
