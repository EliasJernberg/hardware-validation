# Mesa #1852 Native Gallium QBO on J773g

The exact Mesa `226138d4cee195f090c652b77acef48575613148` Gallium overlay loaded on the stock J773g kernel `7.3.0-j773g-w4248`. Five live OpenGL query runs passed occlusion, transform feedback, conditional rendering, and query buffer writes. The live QBO read back 4096. No GPU faults or recoveries were recorded and the stock library hash was unchanged.

[Native test receipt](https://github.com/aurora-silicon/mesa/pull/1852#issuecomment-7453232888)
