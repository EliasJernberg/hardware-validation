# Linux #5148 native camera panel checks

The three native checks used the sealed camera kernel
`163e7e4ed47cffae9c2e819441fc370f71b35e95` and the exact DT delta from
`55b136a9792b38867b9cba049df4a57136ec9017`. The K114s and J700 DTBs were
byte-identical to their stock DTBs.

| Board | Native result | Valid buffers | First buffer after DCP present |
| --- | --- | ---: | ---: |
| J615 | LCD notch, 2880×1864 shown, 2880×1800 cropped at offset 64 | 20/20 each | 174.848 ms shown, 176.666 ms cropped |
| K114s | PROLED pill, 3024×1986 with a 132×78 AR24 plane at (1446, 9) | 20/20 | 471.778 ms |
| J700 | Bezel line, 2408×1506 with a 320×32 AR24 plane at (1044, 0) | 20/20 | 193.367 ms |

Frames were discarded. K114s and J700 indicator planes detached again
after capture closed. All three machines returned to their saved kernel
and Stage 2 with Enforcing, a successful boot, an empty next boot entry,
zero failed units and trial payloads removed. K114s pstore was verified
before the separate same-boot checks. The J714/J716 LCD placement is
outside these rows.

[J615 receipt](https://github.com/aurora-silicon/linux/pull/5148#issuecomment-7519972066) · [K114s and J700 receipt](https://github.com/aurora-silicon/linux/pull/5148#issuecomment-7520878429)
