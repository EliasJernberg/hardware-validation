# Mesa #1957 deferred clears and timestamp queries

The following reports identify exact Mesa head `0a8418cb283fead9942bc22dd774bdcbb76f05b6`.

| Board | Reported live result |
| --- | --- |
| J714s (G17S B1) | On the same kernel and hardware, the earlier Zink GL/GLES clear-only workload returned device loss. The replacement passed timestamped GL and GLES clears at depths 1, 4 and 16 and the GL triangle controls at depths 1 and 4. The kernel logged zero submission refusals or faults. [Author report](https://github.com/aurora-silicon/mesa/pull/1957) |
| J413 (G14G B0) | 269 Asahi suite passes with two skips. Twenty live Vulkan deferred-clear and timestamp-query cycles matched readback and had nonzero monotonic timestamps. Twenty compute iterations were bit exact. Zero new kernel log messages. [J413 report](https://github.com/aurora-silicon/mesa/pull/1957#issuecomment-7462589302) |
| J613 (G15G C0) | The deferred-clear unit test passed. All three desktop-GL clear depths passed in both default and verifier modes. Both triangle controls passed, with zero kernel or GPU faults or submission refusals. [J613 report](https://github.com/aurora-silicon/mesa/pull/1957#issuecomment-7462658989) |

The J413 trial covered direct Vulkan behavior. The J613 trial covered desktop GL. The J714s comparison covers the reported G17 Zink GL and GLES failure.
