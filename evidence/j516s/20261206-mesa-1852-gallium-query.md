# Mesa #1852 Native Gallium QBO on J516s

The exact Mesa `226138d4cee195f090c652b77acef48575613148` Gallium overlay loaded on the stock J516s kernel `7.3.0-f3822`. Six native suites and all five targeted regression checks passed. Live OpenGL 4.6 covered fresh query slots, occlusion, conditional rendering, transform feedback, timestamps, and QBO reads. The flushed-query stress run passed 32/32 iterations. The overlay was cleaned up and no GPU faults or hangs were reported.

[Native test receipt](https://github.com/aurora-silicon/mesa/pull/1852#issuecomment-7453319071)
