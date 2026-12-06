# J716c Mesa robust-index batching

The [Mesa #1948 author](https://github.com/aurora-silicon/mesa/pull/1948)
reports testing head addc2bceb096e16674542b61d6f109c7bf3921af against
base eae5e1a3ca5 on J716c M5 Max. Both Vulkan CTS arms passed all
9,775 selected cases with no new GPU errors. In one profiled game
run per arm, repair launches fell from 37.6 to 2.8 per frame and
repair time from 0.172 to 0.033 ms. Neither arm had GPU faults or
recoveries. The reported FPS difference is within run-to-run spread.
