# Aurora Platform #61 temporary LUKS2 keyslot timing on J473

The author reported loop-file measurements on an M2 mini (J473) using signed Fedora KDE root image build `47682759204` (14,889,779,200 bytes, 6.3 GB used). The NOCOW loop file was on the internal SSD with direct I/O and 4 KiB sectors. The comparison used the converter's 64-byte random key and verified filesystem content after unlock.

| Operation | Argon2id | PBKDF2 with 1,000 iterations |
| --- | --- | --- |
| Reencrypt, 1 GiB shift | 37.10 s / 30.52 s | 28.04 s |
| Reencrypt, 32 MiB shift | 110.05 s / 115.67 s | Unmeasured |
| Open with temporary key | 2.07 s | 0.06 s |
| Resize with temporary key | 1.96 s | 0.01 s |

Aurora Platform #61 at `1cb3d3cf0dadd6e91a33e0fa327589f139027bb5` changes the temporary slot KDF. The timing is for the reported command-line loop-file test, with PBKDF2 reencrypt timed at a 1 GiB shift. Independent local regular-file validation confirmed PBKDF2/1000 in the temporary slot, Argon2id in the later password and recovery slots, and rejection of the random key after slot removal.

[Native measurements and setup](https://github.com/aurora-silicon/aurora-platform/pull/61)
