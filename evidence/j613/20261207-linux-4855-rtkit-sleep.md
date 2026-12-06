# J613 RTKit boot and sleep verification

The [J613 report](https://github.com/aurora-silicon/linux/pull/4855#issuecomment-7460469232)
identifies Linux #4855 head 13517c731027bdac2cc1bcedd79c0980c89f473e,
kernel 7.3.0-rtkit4855-ARCH+, firmware 27.2 and 16 KiB pages.
Eight active C RTKit instances initialized. Both one 12-second s2idle
cycle and one 15-second deep cycle resumed cleanly with protocol v12
re-init, live display, battery and PMP readings. No failed units or
RTKit errors, warnings or timeouts were reported. Exact retained and
OSLog host suites passed. The live PWRGATE 0x202 ACK and Rust GPU RTKit
were outside this trial because no driver called PWRGATE and the GPU
did not bind against the older DTB.
