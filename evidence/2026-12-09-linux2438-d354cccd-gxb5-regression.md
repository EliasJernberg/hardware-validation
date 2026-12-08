# Linux #2438 GPU regression on the gxb5 batch

GX-ROWS tested the combined kernel `1e2a318e2757b631c086b60840140b7915782356` built from a batch containing Linux #2438 at `e08691360a70bb8128470d58b69a7c8d8eb22962`. The three driver files changed by the PR (`boot.rs`, `glue.c`, and `hw.rs`) match byte-for-byte between the tested batch and current PR head `d354cccdf39d417278b5d9433c2bb438c2b11105`. [Native batch receipt](https://github.com/aurora-silicon/linux/pull/2438#issuecomment-7496744399) [Batch build](https://github.com/aurora-silicon/cloud-build/actions/runs/47892883880)

| Machine | GPU family | Result |
| --- | --- | --- |
| J615 | T8122 G15G | glmark2 passed three times with scores 9997, 9940 and 9916. No oops or DART faults. |
| J713 | T8132 G16G | vkcube passed three 300-frame runs and s2idle passed. No warnings or oops. |
| J616s | T6040 G16S | glmark2 passed three times with scores 22597, 22512 and 22633. No kernel errors or oops. |

This is a combined-kernel regression row on G15G/G16. T6030 G15S target admission and rendering still need their device row.
