# J716s headphone routing trial for asahi-audio #49

The [tester](https://github.com/aurora-silicon/asahi-audio/pull/49#issuecomment-7421370257)
ran `df2df35` with the J714 match rules adapted for a J716s, kernel
7.3.0-1-53 and speakerguardd v2. Plug-in selected the headphone
filter, hid the raw jack node and left the DAC at unity. A detached
filter measurement matched the reported gain curve within 0.1 dB.
An unexpected foreign output link muted the jack until the link
was removed.

The earlier head fell back to built-in speakers when filter
readiness timed out with headphones still plugged. A
[follow-up tester comment](https://github.com/aurora-silicon/asahi-audio/pull/49#issuecomment-7421824932)
reports testing a routing guard on J716s. Both observations precede
the current PR head `f8e47333`. Exact-head J714 physical testing
remains outstanding.
