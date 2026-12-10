# Linux #5295 capture privacy v2: PROLED machine row on K114s

On a one-shot trial boot of K114s (M5 Pro MacBook Pro, PROLED, no camera
light) with a fleet-config kernel of
https://github.com/aurora-silicon/linux/pull/5295 at its head (kit `e6512b26`,
strict mode, GNOME, ramoops on the trial entry): the camera is gated by
default (no camera light, ownership "kernel"), and the camera, main
microphone, low-power microphone and mixed captures were admitted only after a
present carrying the indicator. A style switch while capturing left the
uncovered counter at 0, panel off revoked a running stream and refused a
reopen while dark, and capture worked again after relight. The boot logged no
kernel warning and pstore stayed empty.

Eyes on the panel (the pill shape) are still to do. The Mac returned to its
saved default, byte-identical. No camera frames or microphone samples were
kept.

[Draft pull request](https://github.com/aurora-silicon/linux/pull/5295)
