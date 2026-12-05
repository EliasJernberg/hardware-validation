# Fedora #647 exact Plymouth RPM on J473

A separate native F45 extraction used RPM SHA-256
`c28730d4e80769c974e32b78e007a52bfc66a13bcc4e17d6eb7dc62c0656afee`
from exact Fedora commit `639876bcaee3cf45ef0f6708a5e45259524cfa1d`.
All 14 packaged files and six RGBA prompt PNGs were present on both J473
and J616s at the expected dimensions, with matching prompt asset hashes and
script references. Both machines reported SELinux Enforcing and zero failed
units. The run exercised the package payload and did not exercise an
installed LUKS boot.

[Exact F45 J473 and J616s payload report](https://github.com/aurora-silicon/fedora-aurora/pull/647#issuecomment-7446600510).
