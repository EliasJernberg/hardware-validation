# Corrected Edge fleet trial c12060957

The guarded trial booted kernel `078b889fe0b2060d21d1af95bccd7807032b7329`
from GitHub Actions artifact `15957188073`. It includes the XR24 revert
in Linux #4600 and the G17 overflow fix in #4611. The fleet overlay used
Aura `be655e8e` and Mesa `77247a69`. The fleet owner used `PROMOTE=0`.

| Board | Trial boot | s2idle | Post-wake |
| --- | --- | --- | --- |
| J413 | a82fbe50 | 1 pass, 0 failures | One connector, 2/2 DCPs, Wi-Fi ping succeeded |
| J473 | 9a118b20 | 1 pass, 0 failures | One connector and 2/2 DCPs |
| J616s | 9c48dfd5 | 1 pass, 0 failures | One connector, 3/3 DCPs, Wi-Fi ping succeeded |
| J316s | 3b3f4ef4 | 1 pass, 0 failures | 3/3 DCPs and Wi-Fi ping succeeded. Connector count stayed at the baseline of zero |

All four trial logs report SELinux Enforcing, zero failed units, zero GPU
kernel errors, and zero post-wake oopses. The harness then requested the
production reboot. J473's raw verdict flagged the external Bluetooth keyboard
as disconnected. The owner accepted the row after confirming the controller
remained present. Bluetooth keyboard reconnection has no positive result
from this trial.

J713 and K114s were unreachable at the start. J700 remained on its existing
boot for hands-on work. This fleet cut recorded four passes against a
five-pass automatic fleet-tag threshold.

[Corrected-main build and release workflow](https://github.com/aurora-silicon/linux/actions/runs/47571115415).
[Exact kernel build artifact](https://github.com/aurora-silicon/linux/actions/runs/47571115415/artifacts/15957188073).
