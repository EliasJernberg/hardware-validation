# Linux #4760 render retirement stamps on J473

The contributor reports J473 M2 mini with firmware 27.2 and a guarded,
matching-DTB one-shot of Linux `3cae5f04e2705f8a8f3ae0e6d3d491443b8c1751`.
This row used Mesa candidate `6ae3b2e7`, before the final Mesa
availability-resolver change.

- The kernel exposed the retirement-stamp capability. Query and
  timestamp CTS gave 585 pass, zero fail and eight unsupported.
- Render checksum controls passed. The contributor reports zero
  GPU faults, AVCs or oopses, and verified return to the saved boot.
- The final Mesa `b7ad7b5c` J473 performance row remains open.

[J473 result](https://github.com/aurora-silicon/linux/pull/4760)
