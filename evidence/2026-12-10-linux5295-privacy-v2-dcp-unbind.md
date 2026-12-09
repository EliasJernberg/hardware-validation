# Linux #5295 capture privacy v2: DCP unbind on J700

On a one-shot trial boot of J700 (Neo) with a fleet-config kernel of
https://github.com/aurora-silicon/linux/pull/5295 (kit `cbd3c0b7`, strict
mode), the contributor unbound the display aggregate while the camera
streamed. The stream was revoked ("capture revoked: the privacy indicator is
no longer shown"), and every new camera and main-microphone open was refused
because no display could show the indicator. The uncovered counter stayed at
0 and the boot logged no kernel warning.

A rebind was not tried: the DCP display aggregate cannot be rebound in its
firmware. The restore reboot brought the display back, and the Mac returned
to its saved default, byte-identical. No camera frames or microphone samples
were kept.

[Draft pull request](https://github.com/aurora-silicon/linux/pull/5295)
