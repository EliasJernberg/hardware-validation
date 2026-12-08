# alsa-ucm-conf-asahi #45 J473 and J700 UCM configuration verification

GX-ROWS tested exact source `f7ad8fb805c764e31c5dc08a8f568dd7f994b0a7`
on native ARM64 Fedora 45 on J473 (M2) and J700 (A18 Pro). Every
`aop_audio` UCM file passed `snd_config_load` with libasound 1.2.16.1
on both machines. The checks were silent and read-only.

The test used the production kernel. The live card-verb activation
check with the paired kernel change remains open.

[Exact-head two-family verification](https://github.com/aurora-silicon/alsa-ucm-conf-asahi/pull/45#issuecomment-7513943129)
