# Microphone indicator prototype trials

The lab lanes measured the time from the indicator request to matching
DCP present and the first userspace read. The paired trials discarded the
audio. Each measured panel-off case refused capture before a present or
read. The rows used matched trial DTBs and restored the saved boot.

| Machine and trial source | Microphone | Request to present | Request to first read |
| --- | --- | ---: | ---: |
| J615, `6def34fe` plus the Air prototype patch, `7.3.0-aurora-mic-hq1` | Main array | 18.160 ms | 33.781 ms |
| J413, same Air prototype | Main array | 29.428 ms | 45.583 ms |
| J615, Air integration `74ec56b0`, `7.3.0-aurora-mic-hq2` | Main array | 17.400 ms | 32.988 ms |
| J616s, `6def34fe` kernel with module and DTB from `b9c92c53` | Main array | 4.105 ms | 19.539 ms |
| J700, PRONEO prototype `63a1e8ba`, `7.3.0-aurora-mic-proneo` | Main array | 9.872 ms | 26.549 ms |
| J700, same PRONEO prototype | Low-power mic | 13.954 ms | 290.766 ms |

On the J615 integration kernel, a 15-second s2idle interrupted capture.
Re-prepare requested a fresh indicator presentation, and the first
post-wake read followed the matching present by 13.5 ms. The J616s combined
trial retained the low-power indication when the main array closed and
confirmed a fresh main-array presentation after a 12-second s2idle.

The J413 Air prototype also reported a trackpad RTKit crash and a DCP
initialization error. The saved kernel restored cleanly. The early K114s
trials verified boot and restore only. The wrapper did not reach a capture
measurement at the greeter.

These rows apply to the listed prototypes. The later integration in
Linux #5124 needs its own results.

[Microphone indicator follow-up](https://github.com/aurora-silicon/linux/pull/5124)
