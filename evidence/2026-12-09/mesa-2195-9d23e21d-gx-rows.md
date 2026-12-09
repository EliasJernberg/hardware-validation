# Mesa #2195 cooperative matrix feature on J700, J473 and J316s

The three-family Borealis overlay tested Mesa `9d23e21dc0275e84acbe93cc6a92c97e12dffd1e`. The mapped `libvulkan_asahi.so` had SHA-256 `77b83f41cb5db3ea8d15675596e0a215189b0b5f62471cd231631c77bf4c0a5b`. The shader cache was disabled and the built-in speakers were silent. Tainted evidence: no. [Overlay build](https://github.com/aurora-silicon/mesa/actions/runs/48211024086)

| Machine | GPU | Normal and spill modes | `cooperativeMatrixRobustBufferAccess` | New GPU faults |
| --- | --- | --- | --- | --- |
| J700 | G17P B1, AGX3 | 2/2 pass | 1 | 0 |
| J473 | G14G B0, AGX2 | 2/2 pass | 0 | 0 |
| J316s | G13S C0, AGX1 | 2/2 pass | 0 | 0 |

`cooperativeMatrix` was 1 in all six arms. These rows cover feature admission and complement the separate controlled J700 and J713 robust access results. [Three-family feature results](https://github.com/aurora-silicon/mesa/pull/2195#issuecomment-7538533530) [Two-family robust access results](mesa-2195-9d23e21d-trb-2fam.md)
