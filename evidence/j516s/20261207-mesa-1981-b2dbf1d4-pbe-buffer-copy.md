# J516s Mesa #1981 queued buffer-copy validation

The [maintainer's J516s report](https://github.com/aurora-silicon/mesa/pull/1981) identifies Mesa `b2dbf1d4beba36e87c0826c4825633e82cf32299` on the M3 Pro (T6030, G15S B1), running Linux `7.3.0-m3fix-m3p156`. All eight selected Vulkan buffer-copy CTS cases and the capability unit suite passed. Both the 32 MiB and 64 MiB depth-four copies verified byte-exact, with zero reported GPU faults.

Interleaved A/B trials with the PMP memory floor active reported 8.1% to 10.0% lower copy time across both sizes and queue depths one, four and eight. These measurements cover the reported memory-floor configuration. The stock kernel was restored.
