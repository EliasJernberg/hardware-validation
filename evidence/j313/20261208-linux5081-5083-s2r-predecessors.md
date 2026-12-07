# Linux #5081–5083 J313 suspend-to-RAM predecessor results

The contributor reports separate J313 M1 MacBook Air tests with OS firmware 13.5 and system firmware 27.2. The tested kernel revisions preceded the published PR heads. The author reports unchanged patch content across the corresponding rebases.

| PR | Booted revision | Observed result |
| --- | --- | --- |
| [Linux #5081](https://github.com/aurora-silicon/linux/pull/5081) | `7c824b30a7a16546f4953b2c1f54d4a29eb4d1ca` | Three deep wakes with no cluster timeout or mux timeout. Display, GPU, Wi-Fi, Bluetooth, NVMe and AOP recovered. |
| [Linux #5082](https://github.com/aurora-silicon/linux/pull/5082) | `839e46d431e6bd05abcceea49a034d58cb51abf7` | Three deep wakes, with clean AOP sleep and wake handling. Audio and HID recovered. Reported 600-second average sleep draw was 0.1289 W against an earlier 0.133 W baseline. |
| [Linux #5083](https://github.com/aurora-silicon/linux/pull/5083) | `03758dd683be` (reported prefix) | Dry-run and refused-sleep controls kept the endpoint rail unchanged. Three committed wakes recovered PCIe, Wi-Fi, Bluetooth and display. The same-boot 600-second A/B reported 0.1202 W with the rail off and 0.1289 W with it on. |
