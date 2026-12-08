# Mesa #2119 indirect draw regression on J616s and J473

GX-ROWS used exact `cfe32ca7f2aca7fc347c5e8aba4a0b753af84de6` from the
Fedora 45 ARM64 overlay build 48050977827. The archive matched SHA-256
`d79625a78f7eb754ba2e27833600a927a52649b45b8e768a5f524056e9e73a7b`.
The rendered version identified the tested commit and the running test
process mapped the overlay's `libvulkan_asahi.so`.

An indirect draw list with one drawable entry and three empty entries
rendered the expected `[48, 180, 96, 255]` pixel. The 32-step SSBO
compute chain also returned bit-exact results. Both tests passed in
normal and forced-spill modes on J616s (M4 Pro) and J473 (M2), without a
reboot and with zero new GPU faults. This receipt covers the listed
draw and compute workloads on these two machines.

[Exact-head hardware verification](https://github.com/aurora-silicon/mesa/pull/2119#issuecomment-7516119095)
