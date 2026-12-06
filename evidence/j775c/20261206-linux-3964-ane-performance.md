# J775c ANE bridge performance observation

The [Linux #3964 author](https://github.com/aurora-silicon/linux/pull/3964)
reports J775c UNet-320 measurements on kernel `5f7173c8b5aa` with its
DT manually amended. The author states that the amendment matches
the J775c DT edit in `7f74912e9c1f`. With the amended DT, reported
medians were about 0.82–1.21 ms versus 2.52–2.65 ms without it.
The author reports unchanged accuracy and clean runs after idle
power-down and three s2idle cycles. This records measured results
from the manually amended build.
