# J773g Mesa #1977 queued buffer-copy validation

The [maintainer's J773g report](https://github.com/aurora-silicon/mesa/pull/1977) identifies Mesa `76a2c8f2f5787ce43865a2d0594e9971736d5917` on the M4 Mac mini (G16G B0), running Linux `7.3.0-j773g-w4248`. All eight selected Vulkan buffer-copy CTS cases and all 542 capability cases passed, with zero GPU faults.

The interleaved comparison against Mesa `107fe1fd` passed byte-exact verification at 32 MiB and 64 MiB and at queue depths 1, 4 and 8. The reported throughput at depth 8 rose from 46.3 to 47.2 GiB/s for 32 MiB and from 46.4 to 47.2 GiB/s for 64 MiB. The result covers the tested 32 MiB and 64 MiB queued buffer copies on G16G.
