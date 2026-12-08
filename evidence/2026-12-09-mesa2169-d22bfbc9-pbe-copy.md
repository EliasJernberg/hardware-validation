# Mesa #2169 G17P queued PBE buffer copy on J616s and J700

GPU-UNGATE tested Mesa `fb054da3b91f19d6b8173f83ffd5b6158d3d459c`, which has the same Git tree as PR head `d22bfbc9beae361b0f64602357725ab777ce24d8`, against baseline `8ae7e240`. Both machines used the same saved Edge kernel and a userspace Borealis ICD overlay. The candidate libvulkan_asahi.so digest was `d3f8107c6b4a57c905fc585e6edee8f3ba71188cc00b0ee31097c39924234ee5`.

- J616s (20 active GPU cores) was eligible for queued PBE copies. Interleaved 64 MiB copy runs had 40 samples per arm and depth in the final round. Median throughput went from 154.91 to 168.00 GB/s at depth 8 (+8.45%) and from 153.01 to 164.86 GB/s at depth 16 (+7.75%). Depths 1 and 4 were at parity within 0.4%. A marker build separately confirmed PBE engagement.
- J700 (five active GPU cores) retained the batched compute path. The depth 1 result was 25.95 GB/s for both arms. Depth 4 and depth 8 medians changed by +1.56% and +3.21% within the observed run-to-run variation.

Both arms passed the same 80 buffer-copy CTS cases on each board. J616s also had identical memory-requirement results (160 pass and 80 unsupported) and passed all 1,660 synchronization copy cases in both arms. No new scoped GPU errors, AVCs or failed units were reported. [PR and native results](https://github.com/aurora-silicon/mesa/pull/2169)

A separate J773g (G16G B0, 10 active GPU cores) receipt reports an exact `d22bfbc9beae` Borealis overlay on `7.3.0-j773g-main+`. All eight buffer-to-buffer CTS cases passed. A queued 256 MiB copy probe returned bit-exact data with zero new kernel GPU or MMU faults. This covers G16G non-regression at the recorded commit. [J773g native receipt](https://github.com/aurora-silicon/mesa/pull/2169#issuecomment-7530286060)
