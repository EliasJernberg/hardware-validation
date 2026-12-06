# gpubench #69 J616c Metal records

- Record revision: `84fa5c28a4d9fdfb680874df1599c68ac09b37c7`. The records use suite `035d07d`.
- Target: J616c 40-core M4 Max, macOS 27.2.1 build 26B131, automatic energy mode, AC power.
- The full sweep recorded 185 passes, 22 skips and two Metal command-buffer failures on the ray-tracing stamps-frame cases. The companion multi pass contains 20 successful rows without verification. The pinned standard reference contains 62 verified successful rows and 20 skips.
- Scope: collected macOS Metal results. The report supplies no matching Linux comparison or powermetrics trace. The published JSONL row counts and SHA-256 hashes were rechecked independently.
- Source: https://github.com/aurora-silicon/gpubench/pull/69
