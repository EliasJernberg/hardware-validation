# ALARM #624 J613 Stage 2 commit service

The operator compared packages 20261023-22 and 20261023-23 at ALARM `9592dba7e5f1e515b4526f4c1fd9cb2312b35e8b` on J613 M3 Air with a booted Stage 2 trial. The old package rejected the existing probe-wait argument. The replacement service exited successfully, committed the pending Stage 2 trial and retained the previous Stage 2 image. The package test suites passed 179/179 and 30/30. Tainted evidence: no. [Author's exact-head test](https://github.com/aurora-silicon/alarm-aurora/pull/624)
