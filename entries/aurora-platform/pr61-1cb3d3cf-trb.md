# `aurora-silicon/aurora-platform#61` (`1cb3d3cf0dad`) — 3-Mac / 3-Family Native `aarch64` Verification

- **Date:** 2026-12-08
- **Repository:** `aurora-silicon/aurora-platform`
- **PR:** `#61` (`initrd-root: PBKDF2 for the conversion's random-key slot`)
- **Exact Head SHA:** `1cb3d3cf0dadd6e91a33e0fa327589f139027bb5` (source archive sha256 `c76343a2c3864de177bc78c91c9613923135c9073c23c68c1125c9cb4ca281c2`)
- **Tainted:** no

## Verification Method (Zero-Reboot, Disposable Regular-File Fixture)

On each target Mac (native `aarch64`, Fedora Aurora `cryptsetup 2.8.8`, zero host disks/partitions/`/dev/mapper`/services touched):
1. Ran `python3 -m unittest -v tests/test_sep_seal.py` (30 tests).
2. Extracted the exact `cryptsetup()` shell wrapper from `libexec/aurora-initrd-root` at `1cb3d3cf0dad` and sourced it.
3. Ran `cryptsetup reencrypt --encrypt --disable-locks --reduce-device-size 32M --type luks2 --batch-mode` on a disposable `64 MiB` regular file under `/tmp`, verifying `Metadata area: 262144 [bytes]`, slot 0 `PBKDF: pbkdf2` + `Iterations: 1000`, and zero `argon2` slots.
4. Added two user/recovery keyslots via `cryptsetup luksAddKey` through the same wrapper and verified both received `PBKDF: argon2id`.
5. Removed slot 0 (`cryptsetup luksKillSlot ... 0`) and verified both later passphrases unlock (`--test-passphrase`) while the original 64-byte random key is rejected.

## Hardware Matrix

| Board | SoC | Kernel | `test_sep_seal.py` | Wrapper `reencrypt` (32 MiB) | Slot 0 KDF | Added Slots | Post-Kill-0 Auth | Fault Delta | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `J713` (MacBook Air 13-inch, M4) | `T8132` | `7.3.0-669c36d9743b` | `30/30 OK` (`3.283s`) | `260 ms` (`262144 B` hdr) | `pbkdf2` / `1000` | `2x argon2id` | PASS | `0` | **PASS** |
| `J700` (MacBook Neo, A18 Pro) | `T8140` | `7.3.0-669c36d9743b` | `30/30 OK` (`3.343s`) | `233 ms` (`262144 B` hdr) | `pbkdf2` / `1000` | `2x argon2id` | PASS | `0` | **PASS** |
| `K114s` (MacBook Pro 16-inch, M5 Pro) | `T6050` | `7.3.0-f5f6446c0265` | `30/30 OK` (`4.114s`) | `192 ms` (`262144 B` hdr) | `pbkdf2` / `1000` | `2x argon2id` | PASS | `0` | **PASS** |

## Scope & Safety
- Exercises the exact `cryptsetup()` wrapper behavior (`pbkdf2`/`1000` on `reencrypt --encrypt` only; default `argon2id` preserved on `luksAddKey`) natively with Fedora Aurora's `cryptsetup 2.8.8` across M4, A18 Pro, and M5 Pro; complements hosted full-initrd `tests/loop-conversion` CI (`47997894423`) and `J473` loop-file A/B evidence (`06417dce`).
- Zero reboots (honors `K114s` kernel-trial freeze), speakers silent, Stage 1 / LocalPolicy / host disks untouched.
