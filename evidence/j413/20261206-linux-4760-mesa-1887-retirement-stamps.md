# Linux #4760 and Mesa #1887 render retirement stamps on J413

The contributor reports J413 M2 Air with firmware 27.2 and a guarded,
matching-DTB one-shot of Linux `3cae5f04e2705f8a8f3ae0e6d3d491443b8c1751`
with Mesa `b7ad7b5c1fecf9483813bdd7ee5a560a5fe7ec43`.

- All 3,309 measured query submissions contained one render command.
- Occlusion overhead fell from 205–313 µs to 0–16 µs across the
  reported runs. Query and timestamp CTS gave 585 pass, zero fail,
  and eight unsupported. All five workload CRC checks passed.
- The report records zero GPU faults, AVCs or oopses, SELinux
  enforcing, zero failed units and a verified saved-boot return.

[Linux result](https://github.com/aurora-silicon/linux/pull/4760) ·
[Mesa result](https://github.com/aurora-silicon/mesa/pull/1887)
