# Linux #4760 and Mesa #1887 regression on J615

The contributor reports a guarded J615 M3 Air (T8122, firmware 27.2)
one-shot of Linux `3cae5f04e2705f8a8f3ae0e6d3d491443b8c1751` using its
matching DTB and Mesa `b7ad7b5c1fecf9483813bdd7ee5a560a5fe7ec43`.

- Feature word bit 53 was absent on this M3 runtime, as expected.
- The occlusion and timestamp CTS subset passed 593/593. Query overhead
  remained near zero, and all five workload CRC checks passed.
- The boot was clean. The report records zero GPU faults or AVCs and
  verifies return to the saved boot with SELinux enforcing and zero
  failed units.

[J615 result](https://github.com/aurora-silicon/linux/pull/4760#issuecomment-7454992131)
