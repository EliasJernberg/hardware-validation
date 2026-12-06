# Linux #3398 external idle wake on J716c

At exact `67f48bf1fc721fdd1a03f5b248e6ffecf6ada116` on J716c with firmware 27.2, the contributor verified both external 4K monitors on a TS5 dock recovered after all four external DCPs entered idle power-off. Both late attachment and unplug/replug worked. The replug produced no link faults, timeouts, or wake and DART errors.

External-display DPMS, DP audio power sequencing, suspend after idle-off, and matched stock comparison remain open.

[Exact J716c result](https://github.com/aurora-silicon/linux/pull/3398#issuecomment-7450399805)
