# J714s H.264 guarded metadata encode

The [J714s report](https://github.com/aurora-silicon/linux/pull/4877#issuecomment-7461743944)
identifies Linux #4877 head cc78d47795455e6e0eaabb237c44f26d20759e1e in kernel 7.3.0-j714s-b13+.

The report covers four eight-frame live encodes, including two at
1152x2048. Both 2048-line cases had exact chroma reconstruction;
the detailed case previously showed degraded P-frame chroma.
The 640-line and 1080-line controls completed. No AVE or DART
faults or kernel warnings were reported.
