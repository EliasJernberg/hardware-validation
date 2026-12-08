# J713 panel-off AC power comparison, first A1 attempt

**Result: invalid measurement window.** The first stock-route control run on J713 stopped after the USB-C power-delivery topology changed during sampling. One USB-C input went offline between adjacent samples, while the other remained online and the battery continued to report full. The stopped window yields no baseline wattage or A/B comparison.

The guarded one-shot boot used [Linux `c6b8bc8891d43297b166f6e73472e07e55e75118`](https://github.com/aurora-silicon/linux/commit/c6b8bc8891d43297b166f6e73472e07e55e75118) and its matched, stock-route J713 DTB. The internal panel was off and no camera capture or microphone PCM stream was running. The operator retained the partial samples and will qualify stable AC input before resampling. Tainted evidence: no.

## Completed A1 retry

The operator collected four 450-second windows on the same stock-route kernel and matched DTB, with the display off, one stable USB-C PD source, a full battery, and unchanged boot and suspend counters. The aggregate excluded 9.14 seconds between sample windows.

| Measurement | Time-weighted result |
| --- | ---: |
| PSTR | 1,727.52 mW |
| PDTR | 1,758.75 mW |
| Power-management wakeups | 0.000/s |
| Interrupts | 496.239/s |
| CPU idle entries | 442.661/s |

This establishes the first control baseline. The comparison with the modified route is still in progress.

## Completed B1 arm

B1 used the same kernel with the J713 ISP route removed. It held a stable single USB-C PD source and full battery for 30 minutes with the panel off. The boot and suspend counters stayed fixed during the arm.

| Measurement | B1 time-weighted result | Change from A1 |
| --- | ---: | ---: |
| PSTR | 1,687.07 mW | −40.46 mW |
| PDTR | 1,830.65 mW | +71.90 mW |
| Power-management wakeups | 0.000/s | 0.000/s |
| Interrupts | 464.555/s | −31.684/s |
| CPU idle entries | 411.710/s | −30.952/s |

The two power readings moved in opposite directions. The repeated B2 and A2 arms are needed for the comparison.

## Completed B2 arm

B2 ran on the same route-removed boot as B1 with the same single USB-C PD source. The operator collected 1,800.02 seconds with eDP off and unchanged suspend count.

| Measurement | B2 time-weighted result | Change from A1 |
| --- | ---: | ---: |
| PSTR | 1,782.64 mW | +55.12 mW |
| PDTR | 1,781.73 mW | +22.98 mW |
| Power-management wakeups | 0.000/s | 0.000/s |
| Interrupts | 468.175/s | −28.064/s |
| CPU idle entries | 413.954/s | −28.707/s |

After B2, the operator verified the saved kernel, Stage 2 hash, empty next boot entry, enforcing SELinux and zero failed units. The operator then started the final A2 stock-route arm.

## Completed A2 and four-arm comparison

A2 used the same kernel and stock-route DTB. It completed four 450-second windows with eDP off, a full battery, the same single USB-C PD source as the other arms and unchanged boot and suspend counters.

| Measurement | A2 time-weighted result | Stock A1/A2 mean | Route removed B1/B2 mean | Route removed minus stock |
| --- | ---: | ---: | ---: | ---: |
| PSTR | 1,655.37 mW | 1,691.45 mW | 1,734.85 mW | +43.41 mW |
| PDTR | 1,718.02 mW | 1,738.39 mW | 1,806.19 mW | +67.80 mW |
| Power-management wakeups | 0.000/s | 0.000/s | 0.000/s | 0.000/s |

PSTR varied by 72.15 mW between the two stock runs, more than the 43.41 mW difference between route means. The PDTR difference was positive against both stock arms. These measurements describe this J713 run under stable AC input.
