# J313 TAS2770 temperature fault status

The Linux #4543 author validated both TAS2770 amplifiers on a J313 MacBook Air
(T8103, OS firmware 13.5, system firmware 27.2). In the candidate kernel
`7.3.0-j313-batcha+`, both amplifiers reported a clear temperature fault flag
and valid die readings of 28.375 °C and 27.187 °C.

The combined kernel was built at `9603460fc189`. The author matched its
`sound/soc/codecs/tas2770.c` blob `d45b140019bd` to PR head
`4033306681d77ffb53e1582a80c441f6d18fca38`. The PR reports the software change,
readback and compile results. This receipt covers amplifier hwmon status.
Speaker playback and protection were outside this test.

Source [Linux #4543 author report](https://github.com/aurora-silicon/linux/pull/4543).
