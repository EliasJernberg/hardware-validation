# Aura #733 firmware-table checker on J700 and J413

GX-ROWS ran the userspace checker from
`1f86813a009226ef11569d317693458d38276ccc` with Python 3.15.2 on J700
(T8140) and J413 (T8112), both running Linux
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`. Both runs reported equality
for 79 firmware releases and seven GPU image rows. The generator emitted 46
rows, and all five equivalence and mutation tests passed on each Mac. The
same five tests passed on the x86-64 buildbox.

These are native userspace tooling checks. The operator did not install
or boot a Stage 2 binary from this revision.

[Exact-head native tooling report](https://github.com/aurora-silicon/aura/pull/733#issuecomment-7509853472)
