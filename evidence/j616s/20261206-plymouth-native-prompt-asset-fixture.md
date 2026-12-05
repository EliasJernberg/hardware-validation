# Plymouth prompt asset fixture on j616s

The validation lane reports 13/13 native arm64 geometry, prompt asset and prompt state tests on j616s (Apple M4 Pro T6040), with SELinux enforcing and zero failed units. The running kernel was `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. The row exercised exact theme sources on the running system. It did not boot a candidate initrd or unlock a LUKS root.

- Fedora #647 `f940ca5c789248b260de7308a891d5c680a67a82`. The source fixture passed and the exact RPM still lacks six new file-list entries. [Native row](https://github.com/aurora-silicon/fedora-aurora/pull/647#issuecomment-7445922438), [Packaging finding](https://github.com/aurora-silicon/fedora-aurora/pull/647#issuecomment-7445867690).
- ALARM #567 `2dcbee94009d9a682fec8f530fe7bd8a6ace99b3`. [Native row](https://github.com/aurora-silicon/alarm-aurora/pull/567#issuecomment-7445922771).
- NixOS #461 `c44424a6f8a746d97fa6cecce820a4347e7ed322`. [Native row](https://github.com/aurora-silicon/nixos-aurora/pull/461#issuecomment-7445923103).
