# Vane quantized NE validation on H16 and H17

The contributor reports exact-head native runs on an M4 Air (H16) and an M5 Air (H17) at Vane `b0473e7e793993c8bdaebb6d8c8d16e28a80785b`. Output matched `sim-hwx` byte for byte and both journals were reported clean. The report identifies the chip generations and product families. Specific board IDs and the program-by-program results for this revision are unspecified.

The non-strict SOK and software fp16 cases are covered by the contributor’s separate host regressions. This hardware receipt covers the reported native checks.

[Contributor’s exact-head report](https://github.com/aurora-silicon/vane/pull/41#issuecomment-7458524604)

## Follow-up at 128c8d6e4d414a01b759015dcc5267716655643a

The [author's follow-up](https://github.com/aurora-silicon/vane/pull/41#issuecomment-7458921013)
reports a repeat on M4 Air (H16) and M5 Air (H17) of the 320-channel
3x3 SAME mixed-scale, mixed-bias regression. Both machines matched
`sim-hwx` byte for byte and reported `JOURNAL_CLEAN`. Channel 160
returned FP16 `0x1400` in non-strict mode and `0x0000` in
`--strict-verified` mode. The report identifies product families and
chip generations.
