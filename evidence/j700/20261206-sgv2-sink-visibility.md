# J700 silent PipeWire sink visibility check

The Speakerguardd #350 author applied the `node.virtual = false` change from
source `012e9b437ad368e7be6cc706b7d76bb9155f692b` to the running J700 PipeWire
config. The virtual speaker sink gained the Pulse `HARDWARE` flag after the
user audio services restarted. The headphone sink reported `HARDWARE` before
and after. The trial played no audio and used the same running kernel.

The saved before and post-restore hashes differ in the capture. The end of the
capture still shows the trial property. The device owner is tracking the final
configuration separately. The result covers the live sink flags only.

[Author's J700 report](https://github.com/aurora-silicon/speakerguardd/pull/350#issuecomment-7440606627)
