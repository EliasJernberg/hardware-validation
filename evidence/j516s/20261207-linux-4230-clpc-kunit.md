# Linux 4230 J516s CLPC KUnit and boot

The [J516s report](https://github.com/aurora-silicon/linux/pull/4230#issuecomment-7460422360)
identifies Linux #4230 head 6decb5c7614a8e2ac94195bb1a242b2d0864710a
in trial kernel 7.3.0-j516s-m3pass on main 077c55759e5c.
CLPC KUnit passed 29/29 on target and both host CLPC suites passed.
Boot, s2idle and CPU frequency ramp completed without kernel warnings
or oopses. The tested DTB predates the CLPC node, so live binding and
cold-burst CLPC behavior remain outside this row.
