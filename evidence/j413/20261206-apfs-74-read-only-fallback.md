# APFS #74 read-only fallback on J413

Satchlj reports exact APFS `e664d3c5e6ed8c1e581886866f859265a8a99af5`
on a J413 M2 MacBook Air (T8112) running Linux 7.3.0. With default options,
the plain unencrypted control mounted read-write, read data and wrote a
new file. Unmount, APFUSE verification and apfsck passed.

Four synthetic controls with unsupported container read-only compatibility,
Fusion, unsupported volume read-only compatibility, or the reserved volume
compatibility marker each mounted read-only and read data. Each refused
writes and preserved the entire image digest after unmount. No new kernel
errors or failed units were reported.

[Exact FUSE hardware verification](https://github.com/aurora-silicon/apfs/pull/74#issuecomment-7446828735).

The same exact kernel module passed on J413. The plain unencrypted image
mounted read-write with default options. Readback, writes, reflink, hardlink,
symlink, xattr, unmount, APFUSE verification and apfsck passed. The four
controls mounted read-only, refused writes and read-write remounts, and kept
their original image digests after unmount. The tester reported zero new
kernel errors and zero failed units.

[Exact kernel-module hardware verification](https://github.com/aurora-silicon/apfs/pull/74#issuecomment-7446985006).
