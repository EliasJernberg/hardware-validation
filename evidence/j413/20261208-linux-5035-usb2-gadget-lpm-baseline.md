# Linux #5035 J413 device and J713 host baseline

The contributor compared USB2 gadget networking on J413 (device) and J713 (host) using the saved EDGE f5f6446c kernel. With the default hardware L1 setting, the short idle comparison failed, with no successful pings in five tries. With L1 disabled manually, all five pings passed with no errors. With L2 disabled alone, all five failed.

These are diagnostic results on the old kernel. They do not qualify the proposed driver change at e4d080e3a48932c48ed61edbc28cbcd719ce57df. The contributor queued a build for an exact-head J413 and J713 run.

[Contributor's baseline comparison and candidate plan](https://github.com/aurora-silicon/linux/pull/5035)
