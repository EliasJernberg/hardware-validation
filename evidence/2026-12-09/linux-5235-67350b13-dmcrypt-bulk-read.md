# Linux #5235 bulk synchronous read benchmark

The author compared Linux `67350b132bafd2c8e315fb4b463f82db2cad26b6` with baseline `04747869ef12` on M2 Max and M1 Pro using direct I/O against the same installed-file-system file. All independent 8 MiB direct write/read checksum comparisons passed. Tainted evidence: no. [Author's benchmark and traces](https://github.com/aurora-silicon/linux/pull/5235)

| Host | 1 MiB sequential read, baseline to candidate | 4 KiB random read, baseline to candidate |
| --- | --- | --- |
| M2 Max J416c | 653 to 1,282 MB/s | 301 to 299 MB/s |
| M1 Pro | 888 to 1,119 MB/s | 259 to 258 MB/s |

The M2 Max baseline and candidate had the same four unrelated hardware-suite failures against the installed distribution kernel. The separate Linux 7.3 backport had a lower M1 Pro full-workload result and has its own report.
