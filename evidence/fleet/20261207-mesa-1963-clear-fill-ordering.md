# Mesa #1963 clear and fill ordering on J716c, J713, and J313

The [contributor](https://github.com/aurora-silicon/mesa/pull/1963) reports same-day comparisons of exact Mesa head `410789a6503e82359afb34eae2cd892347fbfc0a` against base `eae5e1a3ca5`, with kernel `7.3.0-daily8+` on all three Macs. The reported head driver SHA-256 is `38e55a0a302dee0136aaeda56839d97cd9a7df0e9dd5deaefaddf427d6ba4994`.

For the four directed depth-readback sequences that failed on J716c and J713, each sequence ran 40 times per arm under concurrent GPU load.

| Mac | Incorrect readbacks at base, by sequence | Incorrect readbacks at head, by sequence | CTS cases per arm | CTS passes per arm | CTS unsupported per arm |
| --- | --- | --- | ---: | ---: | ---: |
| J716c (M5 Max) | 21, 40, 40, 40 | 0, 0, 0, 0 | 222,624 | 148,713 | 73,911 |
| J713 (M4) | 17, 6, 8, 11 | 0, 0, 0, 0 | 126,078 | 71,081 | 54,997 |
| J313 (M1) | 0, 0, 0, 0 | 0, 0, 0, 0 | 126,078 | 66,711 | 59,367 |

The fifth sequence reported zero incorrect readbacks in both arms on all three boards. CTS selections covered render passes, image clearing, and multiview on all boards, with additional depth and stencil, draw, and command-buffer cases on J716c. The contributor observed zero CTS differences, crashes, device losses, or new kernel GPU error lines. The native trials cover clear and fill ordering on these boards. The G18G multi-stream path was covered by the contributor's host test.
