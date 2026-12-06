# J613 Mesa #1956 base-parameter draw and rollover

The [J613 contributor report](https://github.com/aurora-silicon/mesa/pull/1956#issuecomment-7462635361) identifies exact Mesa head `cbf3892ac632790f75c2ac09c924a4410554ed8c` on T8122 (G15G C0), with 16 KiB pages and the default kernel command line. The native CPU upload benchmark passed the base-instance correctness check.

Seven live Borealis Vulkan cases matched all 114,688 expected pixels in both default and verifier modes. The cases exercised inline and relocated draw parameters, push updates, indirect fallback, negative indexed offsets, fragment root reads and a 2,500-draw rollover. The reporter confirmed fast-path calls with a debugger and reported zero kernel or GPU faults.

This receipt covers the J613 configuration. The [separate J616s report](https://github.com/aurora-silicon/mesa/pull/1956#issuecomment-7462372648) covers the M4 Pro configuration.
