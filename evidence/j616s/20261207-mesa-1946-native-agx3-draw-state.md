# J616s native AGX3 draw-state fast paths

The [J616s report](https://github.com/aurora-silicon/mesa/pull/1946#issuecomment-7460944365)
identifies Mesa #1946 head 27a753178943581c7d5495e2767947e0bef47d1a on M4 Pro.
The report records 267 passing Asahi tests with two skips and
live pixel readback passes for blend constants, front/back stencil
references, indexed primitive restart and 2,501 draws across a VDM
chunk rollover. Reported CPU recording times per draw went from
109.6 to 10.7 ns for restart enable, 243.7 to 30.7 ns for stencil
reference, and 217.3 to 63.7 ns for blend constants.
