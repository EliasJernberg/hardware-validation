# Mesa #1829 guarded-load overlay results

Both runs used exact Mesa head `9e277f1a1c7eea4843b882ddb98a22a5ec984e3e` in a zero-reboot overlay.

| Board | Coverage | Receipt |
| --- | --- | --- |
| J613 | 36/36 compiler unit tests passed. Plain, coherent volatile and atomic conditional SSBO cases each returned zero mismatches and no new GPU errors. | [Exact J613 report](https://github.com/aurora-silicon/mesa/pull/1829#issuecomment-7451520853) |
| J773g | Borealis device query, compute chain, convolution and deferred rendering passed as live smoke. | [Exact J773g report](https://github.com/aurora-silicon/mesa/pull/1829#issuecomment-7451554290) |
