# J414s RTKit OSLog and s2idle

The [J414s report](https://github.com/aurora-silicon/linux/pull/3384#issuecomment-7387720826)
covers Linux #3384 revision 4971a29aa4cb58db201c11df1a49679b9cd2cd6e
in combined trial edc7818d6f98 with #3310. Both arms passed all
three s2idle cycles. One live OSLog echo was observed in the trial
and none in the base. The trial passed all four NVMe readback
checks and both arms passed all twelve GPU checks. The report
recorded no new DART or RTKit errors, warnings or failed units.
USB root hubs appeared after the first wake and persisted.
The run used the earlier PR revision.
