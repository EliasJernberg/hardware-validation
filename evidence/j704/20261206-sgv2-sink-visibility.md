# J704 speaker sink classification

On J704 with kernel `7.3.0-1-53-ARCH`, Speakerguardd v2 `1.0.0alpha.2-20`
and PipeWire `1.6.11`, the author observed that both user-facing sinks lacked
the PulseAudio HARDWARE flag. Applying just the property from
`012e9b437ad368e7be6cc706b7d76bb9155f692b` to the live graph made both sinks
report HARDWARE. The spatial sink remained the default. The author reported
zero failed units, kernel errors or protection errors.

This is a live graph property check. The package-install and Plasma volume
applet checks are still open.

Source [Speakerguardd #350 author report](https://github.com/aurora-silicon/speakerguardd/pull/350).
