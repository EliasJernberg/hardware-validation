# Linux #5124 final-head microphone rows

Linux #5124 merged as `c88ec7dda7f3`. Its code is the same as
`ad663eadf` (head `acfd3a30` only adds a merge of main). Two guarded
one-shot trials ran on that code with matched DTBs. Both returned to the
saved kernel with zero failed units.

| Board | Case | Result |
| --- | --- | --- |
| J616s | Built-in panel on, HQ raw ALSA | Indicator presented 3.034 ms after the request; first read 18.422 ms |
| J616s | No display lit | Capture refused: kernel -19, ALSA EPERM, no present |
| J713 (+ #5156, kit only) | Built-in panel off, external DP-1 lit, HQ raw ALSA | Admitted; one period read; `capture_privacy_indicator` read `none` while running, `kernel` after; `capture_active` POLLPRI 1 -> 0 |
| J713 (+ #5156, kit only) | All displays off | Capture refused: kernel -19, ALSA EPERM, no event |

[Linux #5124](https://github.com/aurora-silicon/linux/pull/5124) · [panel-off cases](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7536694999)
