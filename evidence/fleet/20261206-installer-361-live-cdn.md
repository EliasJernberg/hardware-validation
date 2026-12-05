# Installer #361 live Apple CDN range check

The author reports a read-only pass on J473 (T8112) and K114S (T6050)
using Installer head `85d9f61f19383b899d6123cfbae1f4d0000d8702` and
kernel `7.3.0-1675a62307d2-47318133913.1-aurora-edge`.

Both Macs opened the live 26B123 IPSW central directory (1,602 ZIP
entries) and passed an explicit one-byte range probe. They reported
SELinux enforcing and zero failed units. The report omits the Aura
version. This test covers read-only ZIP access.

Source [Installer #361 hardware receipt](https://github.com/aurora-silicon/aurora-installer/pull/361#issuecomment-7440196130).
