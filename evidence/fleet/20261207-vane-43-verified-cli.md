# H16 and H17 Vane verified CLI runs

The [Vane #43 author](https://github.com/aurora-silicon/vane/pull/43)
reports testing head 7b67a3cda09e3b0fa63b504f1a317267a1858d77
on M4 Air (H16) and M5 Air (H17). The combined report records
12/12 live runs matching the simulator byte for byte with a
clean kernel journal. Covered operations are identity, batched
and raw-input transpose, batched matrix multiplication, linear
PE and SiLU LUT. The report gives the total across the two boards.
