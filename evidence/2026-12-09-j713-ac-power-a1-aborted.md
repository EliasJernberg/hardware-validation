# J713 panel-off AC power comparison, first A1 attempt

**Result: invalid measurement window.** The first stock-route control run on J713 stopped after the USB-C power-delivery topology changed during sampling. One USB-C input went offline between adjacent samples, while the other remained online and the battery continued to report full. The stopped window yields no baseline wattage or A/B comparison.

The guarded one-shot boot used [Linux `c6b8bc8891d43297b166f6e73472e07e55e75118`](https://github.com/aurora-silicon/linux/commit/c6b8bc8891d43297b166f6e73472e07e55e75118) and its matched, stock-route J713 DTB. The internal panel was off and no camera capture or microphone PCM stream was running. The operator retained the partial samples and will qualify stable AC input before resampling. Tainted evidence: no.
