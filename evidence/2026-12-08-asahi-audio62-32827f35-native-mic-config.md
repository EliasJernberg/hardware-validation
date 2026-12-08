# asahi-audio #62 J473 and J700 WirePlumber configuration verification

GX-ROWS tested exact source `32827f35c73bf8c99bcd7ed6395c3d6f65120043`
on native ARM64 Fedora 45 on J473 (M2) and J700 (A18 Pro). PipeWire's
`spa-json-dump` parsed all five top-level sections of
`conf/wireplumber.conf` on both machines. The check was silent and
read-only. Live matching of the new kernel's standard microphone card
remains open outside this configuration check.

[Exact-head two-family verification](https://github.com/aurora-silicon/asahi-audio/pull/62#issuecomment-7513942324)
