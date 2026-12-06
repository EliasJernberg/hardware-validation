# Linux #4759 fixed HDMI cold boot on J614s

The contributor reports a J614s M4 Pro with desktop firmware 26.6.2,
system firmware 27.2, and the default command line. The test used
kernel `7.3.0-10-1-ARCH` with #4498 and an appledrm module
carrying the matching `dcp-hdmi.c` from `f5c6c5b88192`.
The report does not identify an aura build or compositor.

- Before the change, converter polling started after mode export
  at about 6.4 seconds, with limited 4K120 and rejected HDR modes.
- After the change, converter requests started 1.38 seconds after
  DCP boot and the port reported one clean plug. 3840×2160 at 120 Hz
  with 10-bit RGB HDR10 lit alongside the internal panel without
  reconnecting the cable.
- Zero unexpected unplugs, CEC timeouts, failed systemd units, or
  new kernel errors.

[J614s test report](https://github.com/aurora-silicon/linux/pull/4759)
