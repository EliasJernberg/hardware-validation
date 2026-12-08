# Mesa #2109 physical GPU detach on Lenovo Yoga

EGPU-DESKTOP tested Mesa source
`d9f71139d0884158361d988ac5c3cb1ec6ed84c5` with a GTX 1080 over
Thunderbolt on an x86_64 Lenovo Yoga running Arch Linux
`7.3.6-arch1-2`. The patched Gallium Nouveau client rendered 12,261
frames, reported a graphics context reset when the GPU detached,
and exited cleanly with status 0. The stock client did not complete
clean teardown in the same trial.

The tested source is the topic head of Mesa #2109, which landed as
`ce9ef55a86a28f07a84564e0ea139e263bd78b46`. The result covers
userspace teardown on this machine.

[Mesa change and hardware discussion](https://github.com/aurora-silicon/mesa/pull/2109)
