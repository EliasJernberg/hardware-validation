# J775D AES hardware dm-crypt cross-checks

[Hardware report](https://github.com/aurora-silicon/linux/pull/4440#issuecomment-7462086220)

The report identifies Linux #4440 head e30af49832967f236e153146e42bb9ea07ad502a
on main 5afe919c8cc7 with #3989. The AES engine probed, registered
ECB, CBC and CTR, and autosuspended cleanly. Nine live dm-crypt
mode/key-size combinations matched ARMv8 software output byte for
byte. A CBC-256 cross-check also passed after module reload. No new
DART or AES errors were reported. Sleep and J704 remain outside this run.
