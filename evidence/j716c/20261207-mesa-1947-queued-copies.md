# J716C Mesa queued-buffer-copy trial

The [Mesa #1947 author](https://github.com/aurora-silicon/mesa/pull/1947)
reports testing head f27f2c268533f13d7fdba995b729a59fb7896e92 against
base eae5e1a3ca5.

The queued-copy test passed all eight cases. The CTS comparison recorded
125,367 passes in each arm and no differences or new GPU errors. The
game upload command took 170.3 µs on base and 32.7 µs on head in one
profiled run per arm. No GPU faults or recoveries were reported.
