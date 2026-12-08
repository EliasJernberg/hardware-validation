# alsa-ucm-conf-asahi #45 native microphone configuration verification

GX-ROWS tested exact source `e68ecf2d09046eb3c5099730faabf9a2d45d04d3`
on J473 (M2, Fedora 45 native ARM64). The `libasound` 1.2.16.1
`snd_config_load` parser returned success for both AOP audio UCM files,
`aop_audio.conf` and `mic/HiFi.conf`. The run was silent and read-only.
Live microphone card activation on a laptop remains open.

[Exact-head native test receipt](https://github.com/aurora-silicon/alsa-ucm-conf-asahi/pull/45#issuecomment-7512309876)
