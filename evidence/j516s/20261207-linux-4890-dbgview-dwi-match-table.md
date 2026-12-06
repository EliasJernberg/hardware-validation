# Linux #4890 on J516s

- Revision: `76ceaad54f5bde36d8966e75b26bc69f69b7945d` on Linux base `5afe919c8cc7`; reported kernel `7.3.0-m3fix+`.
- Target: J516s, M3 Pro, T6030.
- Result: The author reported clean loads of apple-dbgview and dbgview-test, zero faults or oopses, and native apple-dbgview KUnit results of 17 passed, zero failed and zero skipped. The DWI match-table case passed.
- Scope: This records module load and KUnit on T6030. It does not qualify the new T6031 hardware match on a T6031 device.
- Source: https://github.com/aurora-silicon/linux/pull/4890
