# J713 Mesa queued-buffer-copy trial

The [Mesa #1947 author](https://github.com/aurora-silicon/mesa/pull/1947)
reports testing head f27f2c268533f13d7fdba995b729a59fb7896e92 against
base eae5e1a3ca5.

The queued-copy test passed all eight cases. Completed copy and buffer
CTS comparisons recorded 117,987 passes in each arm and no differences
or new GPU errors. Later CTS groups were incomplete because a compute
command hung in the base driver's memory.pipeline_barrier run.
