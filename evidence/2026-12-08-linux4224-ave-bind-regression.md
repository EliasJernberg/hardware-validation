# Linux #4224 three-family AVE bind regression check

GX-ROWS tested the Linux #4224 source at `e3176a5c988de8aebc29c79e3856cfd969dbe6d8` in the combined kernel `e73f805748a4` (`7.3.0-aurora-gxb5`). GX-ROWS reports that each file changed by #4224 matched the PR head byte-for-byte and that the batch changes were file-disjoint.

The AVE driver bound on J616s (T6040), J615 (T8122), and J700 (T8140). All three finished with zero oopses, no increase in kernel faults, SELinux enforcing and zero failed services, then restored their saved kernel. These checks cover probe and bind on existing families. The J704/T8142 25G83 probe-only path was outside this run.

[GX-ROWS result and batch provenance](https://github.com/aurora-silicon/linux/pull/4224#issuecomment-7488592054)
