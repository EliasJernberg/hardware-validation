# J714s H17 matmul staging-width trial

The [MIL HWX Compiler #53 author](https://github.com/aurora-silicon/mil-hwx-compiler/pull/53)
reports running all twelve k=256 matmul shapes on J714s with kernel
7.3.0-j714s-b13+. All passed, with bit-identical repeats and no
non-finite outputs, kernel faults or DART faults. Relative L2
error against float64 was 2.86e-4 to 3.08e-4. The PR head at
readback was 4c685ee23171f820c9f27dad4e4dd7148d1c6f07.
