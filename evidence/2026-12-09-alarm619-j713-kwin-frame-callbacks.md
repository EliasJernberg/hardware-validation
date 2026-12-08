# ALARM #619 J713 KWin frame callback pacing

The J713 M4 Air tested exact ALARM package head `768bbfc3820d63f1934da789a921283e40631adf` with stock Linux `7.3.0-1-57-ARCH`, the packaged Mesa, default kernel command line, and no KWin environment overrides. The operator built the candidate and ran both package versions on the same boot in fresh Plasma sessions. Tainted evidence: no. [J713 native A/B receipt](https://github.com/aurora-silicon/alarm-aurora/pull/619)

The repository package had 142 duplicate frame callback timestamps in 827 intervals. The candidate had zero in 828 intervals and zero backwards timestamps. The operator reported zero failed units and zero new kernel errors. This qualifies the tested J713 compositor path.
