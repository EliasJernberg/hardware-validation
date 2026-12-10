# Linux #5295 capture privacy v2: camera-light policy and crisp outline on J713

On one-shot trial boots of J713 (M4 MacBook Air, notch) with fleet-config
kernels of https://github.com/aurora-silicon/linux/pull/5295 (strict mode,
GNOME), a person watched the built-in panel and confirmed each step. GNOME
Shell's own notch drawing was switched off for these boots, as the Shell
change in https://github.com/aurora-silicon/fedora-aurora/pull/692 does.

Kit `1cdb3a8d` (outline drawn as a crisp line): the default style showed only
the dot; the outline style showed a thin crisp line around the notch with no
glow; camera plus microphone split the line green and red; stopping the
captures removed it.

Kit `e6512b26` (the PR head, camera-light policy): the camera alone streamed
with only the hardware camera light on and nothing drawn, and its ownership
attribute read "none". The main microphone alone showed the red dot. Camera
plus microphone showed the red dot only, with no green half. After writing
`on` to `/sys/module/capture_privacy/parameters/camera` (the documented
opt-in) the camera alone showed the green dot again and read "kernel". The
uncovered counter stayed 0 and the boot logged no kernel warning.

The Mac returned to its saved default, byte-identical after each boot. No
camera frames or microphone samples were kept.

[Draft pull request](https://github.com/aurora-silicon/linux/pull/5295)
