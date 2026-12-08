# Mesa #2137 J773g timestamp measurements

The contributor tested exact `e5ab14176c2f8577a04f0d8bb929a5f928e5013e`
on J773g with an Apple M4 G16G B0 GPU. On the baseline `d4ad4a4dce`,
the two failing flushed render modes returned 0.189 and 0.237 ms against
about 10.4 ms for the fence. The exact candidate reported 9.318 and
9.398 ms against 9.411 and 9.539 ms for the respective fences.

The first timestamp in a fresh context was initially unavailable and
returned after 11.456 ms. The flushed compute case took 2.821 ms median.
Fifty early query deletions completed without GL errors or new kernel log
lines, and the contributor reported 31/31 native tests passing.

The first-query trial above measured one result. A separate host review
used the exact flushed reader with a controlled clock and found that
repeated reads before retirement can return different values for batches
without hardware timestamps.

[Native results](https://github.com/aurora-silicon/mesa/pull/2137) · [Independent review](https://github.com/aurora-silicon/mesa/pull/2137#pullrequestreview-6243371150)
