# Linux #5022 pre-rebase SEP and Touch ID bring-up on J804

The contributor reports a one-shot J804 MacBook Pro test before the PR was rebased and before the SEP DART stream-count guard changed. The SEP attached and reached ready, and the random-number device returned data before and after one five-second s2idle cycle. The built-in Touch ID sensor completed its hardware session and reached ready. Fingerprint enrolment and matching, standalone SEP KUnit on hardware and a boot at the review head remain pending. The exact 336db10436f46956e9fb9af3dca24031034aeaf5 report covers builds and lint.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/5022)
