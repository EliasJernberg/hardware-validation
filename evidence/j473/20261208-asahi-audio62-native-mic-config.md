# asahi-audio #62 native WirePlumber configuration verification

GX-ROWS ran a read-only check on J473 (M2, Fedora 45 native ARM64) at
`801066be0d8d1a475c4353580f925ebddc96cc6b`, with kernel
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`. PipeWire's
`spa-json-dump` parsed `conf/wireplumber.conf` successfully and
returned all five top-level sections.

Live card matching with the paired Linux change remains open.

[Exact-head native test receipt](https://github.com/aurora-silicon/asahi-audio/pull/62#issuecomment-7512253504)
