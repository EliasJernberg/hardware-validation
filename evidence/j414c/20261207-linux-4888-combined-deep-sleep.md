# J414c earlier combined deep-sleep trial for Linux #4888

The [contributor](https://github.com/aurora-silicon/linux/pull/4888) reports one deep-sleep and wake cycle on J414c (14-inch M2 Max) with macOS firmware 13.5. The combined kernel was `3160f1e0` with the changes from Linux #4313 and #4411. The same-boot resume count increased from zero to one, and the GPU and display firmware restarted.

Linux #4888 head `912462bbda461fe4db77b0b084cffb4567321785` adds `apple,sleep-tested` to the J414c sleep node. The contributor reported DTB compilation, sleep-binding validation and checkpatch at that head. The hardware cycle above predates that revision and does not verify its default sleep selection.
