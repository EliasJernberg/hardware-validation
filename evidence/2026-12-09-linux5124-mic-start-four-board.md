# Linux #5124 four-board microphone admission

J413, J615, J616s and K114s ran exact Linux
`17e850f79fd027e87309734a7ce24118f35501f1` in guarded one-shot trials
with matched DTBs. Times below are from the request to display
confirmation and the first userspace read.

| Board | HQ present / first read | LP present / first read | Panel off |
| --- | ---: | ---: | --- |
| J413, firmware-27 DTB | 3.536 / 19.477 ms | 8.064 / 50.172 ms | EPERM at start, both |
| J615 | 10.283 / 25.970 ms | 10.907 / 54.968 ms | EPERM at start, both |
| J616s | 7.822 / 23.507 ms | Read succeeded | EPERM at start, both |
| K114s | 6.770 / 24.760 ms | — | HQ opened, capture refused with EPERM |

J413 retained MTP input and the ANE with the firmware-27 DTB. All four
retained the built-in source through a PipeWire restart with the panel
off, then presented the indicator and carried audio after wake. K114s
re-presented 12.345 ms after the request on s2idle wake, with the first
read 17.817 ms later. J615 and J616s reported zero deprecated workqueue
lines. All four returned to their saved kernels. The K114s trial reported
the separately tracked Touch ID service failure.

[J615 and J616s testing](https://github.com/aurora-silicon/linux/pull/5124) · [K114s native receipt](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7521462848)
