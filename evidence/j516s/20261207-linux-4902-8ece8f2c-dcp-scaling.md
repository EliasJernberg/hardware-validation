# J516s Linux #4902 display scaling and fastset

The [J516s report](https://github.com/aurora-silicon/linux/pull/4902#issuecomment-7464848863) identifies Linux #4902 head `8ece8f2cbfcd9f47ce100884a68bf3ad88b4a6f3` in a combined one-shot kernel with #4912, #4903 and #4893 on `b252e32bd5e7`. The 16-inch M3 Pro ran `7.3.0-m3fix-m3p155` with firmware 27.2 and KDE Plasma on Wayland.

The internal 3456 by 2234 panel exposed four standard scaling modes. None advertised six native modes and rejected the 4608 by 2980 virtual mode. Full aspect advertised 18 modes. Test-only atomic commits accepted the virtual mode with Full and Full aspect, and returned `-EINVAL` with Center and None. Live commits switched to the virtual mode and back without allowing a modeset. The digital-output modeset count stayed flat. A five-second s2idle cycle restored the display and Plasma greeter with zero reported DCP or DRM faults.

This row covers the reported J516s KDE configuration and combined kernel. The report records an existing failed legacy audio service on this system.
