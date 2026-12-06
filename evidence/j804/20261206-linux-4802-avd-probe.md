# J804 T8152 AVD probe

The contributor reports a J804 M6 MacBook Pro with system firmware
27.2, using kernel [Linux #4802](https://github.com/aurora-silicon/linux/pull/4802)
at `ff5250f4df5efeeedf37f462c5ada48c7aabb561` on main
`457c5f599`, with `CONFIG_VIDEO_APPLE_AVD=y`. The report names
Stage 2 Aura `faaeed1` plus the J804 GPU patch.

The decoder IOMMU bound, the Kopsia backend registered a V4L2 video
node and a media node, and the contributor observed zero deferred
probes and zero relevant kernel warnings. The report also records a
warning-free W=1 DTB build.

This row covers boot and device enumeration. Userspace video decoding
and suspend with an active decoder context remain open.
