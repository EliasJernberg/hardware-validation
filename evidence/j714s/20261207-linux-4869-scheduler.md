# J714s DRM scheduler bounded drain trial

The [Linux #4869 author](https://github.com/aurora-silicon/linux/pull/4869)
reports a guarded J714s M5 Pro rc77 trial at `96c68002f0c3` with
16 SLC planes and no GPU faults or clamps. Relative to rc74,
kernel-owned GPU idle fell from 2.579 s to 2.390 s and render.tvb
rose from 27.26 to 28.31 Mtri/s. The tester restored stock afterward.
The review head is `27568844`; the report identifies the trial
build separately.
