# J616s VDM bind-tail republish

The [J616s report](https://github.com/aurora-silicon/mesa/pull/1949#issuecomment-7460944672)
identifies Mesa #1949 head c4537b41c99b4cccfa91e58363856a54db17d682 on M4 Pro.
The report records 267 passing Asahi tests with two skips and a
passing live Vulkan pixel readback after 2,501 draws across a VDM
chunk rollover. At 4,096 draws the author measured 28.4 to 6.1 ns
per plain draw and 43.2 to 10.7 ns per indexed draw.
