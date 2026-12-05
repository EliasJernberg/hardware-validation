# Mesa #1741 Borealis overlay on J316S

J316s (M1 Pro G13S C0, AGX2) reported 341.53 µs at render depth 1, 45.55 µs at depth 64 and 252.78 µs at compute depth 4. Both the live Borealis build and the overlay are exact Mesa `343f8395d42f8bf25c3bcb350cf76c695c64d5b8` under signed kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. Compute CRC `27c79e6d` matched, all ten sequential clients passed, and the GPU fault delta was zero. SELinux was Enforcing with no failed units. [Exact overlay results](https://github.com/aurora-silicon/mesa/pull/1741#issuecomment-7444893302).
