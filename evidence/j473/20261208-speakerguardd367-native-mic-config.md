# speakerguardd #367 native microphone configuration verification

GX-ROWS ran silent, read-only checks on J473 (M2, native ARM64) at
`bea90d6801c54b3e33bff6c0f90f93f7508e2da1`, with kernel
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`. Python compilation
and the generator drift check passed. The session suite ran 421 cases
with one skip and zero failures. All 27 generated PipeWire and WirePlumber
microphone configurations parsed as SPA-JSON.

The run covered configuration and session tooling. Live laptop
microphone capture with the paired Linux change remains open.

[Exact-head native test receipt](https://github.com/aurora-silicon/speakerguardd/pull/367#issuecomment-7512252249)
