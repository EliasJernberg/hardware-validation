# Mesa #2140 three-family reciprocal and RGB10_A2 spill checks

- PR https://github.com/aurora-silicon/mesa/pull/2140
- Exact head `03b6eda6240376fa86f7537b9478a90ac618edea`. Fedora 45 `aarch64` overlay from run 48094748716 with its checksum manifest verified.
- GX-ROWS tested on 2026-12-09 AEDT. Headless GBM Zink used the overlay Vulkan ICD. The loaded library path was verified through the process memory maps. Tainted evidence: no.

| Mac | GPU | Normal | Forced spill | New GPU faults |
| --- | --- | --- | --- | --- |
| J700, MacBook Neo | G17P B1 | Pass | Pass | 0 |
| J615, MacBook Air 15-inch M3 | G15G C0 | Pass | Pass | 0 |
| J473, Mac mini M2 | G14G B0 | Pass | Pass | 0 |

On every host in both modes, the reciprocal compute loop reported maximum error `5.14e-08`, and the RGB10_A2 pack/unpack FBO readback was `(333,426,530,3)`.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/mesa/pull/2140#issuecomment-7522408533)
