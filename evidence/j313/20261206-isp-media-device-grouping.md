# J313 camera media-device grouping

The Linux #4545 author tested a J313 MacBook Air (T8103, system firmware
27.2, OS firmware 13.5) with kernel `7.3.0-j313-batcha+`. The media
device reported the platform bus ID, and `v4l2-ctl --list-devices`
grouped it with the video node. The author captured five frames with
no ISP or DART errors.

The author reports combined kernel revision `9603460fc189`. The ISP
source blob named in the receipt, `cc3e8246151a`, matches the blob on
PR head `7bb6aef2240e989a3844a383065a06f43a873f38`. The report omits the
Aura version.

Source [Linux #4545 author report](https://github.com/aurora-silicon/linux/pull/4545).
