# K114s deep-sleep probe and external DCP refusal

The contributor reports a guarded K114s one-shot with the
[Linux #4708](https://github.com/aurora-silicon/linux/pull/4708#issuecomment-7453427275)
DTB changes at `79cba0198c6db60400d07dafd6406170161e842a` on
EDGE `758681358af7`, Aura `dev-413fbc9d`, and the default
kernel command line. The saved default was restored.

The sleep controller probed and advertised deep as the default
memory sleep mode. The saved control exposed only s2idle. Three
deep-sleep attempts with two external displays attached refused
during external DCP quiesce with EBUSY. The boot ID stayed the
same and no reset occurred.

This is a probe pass and a deep-sleep failure for the tested
display setup. The result does not exercise successful deep
entry or resume. The [open review](https://github.com/aurora-silicon/linux/pull/4708#issuecomment-7453137183)
separately tracks incomplete left-back USB-C controller sleep
configuration.
