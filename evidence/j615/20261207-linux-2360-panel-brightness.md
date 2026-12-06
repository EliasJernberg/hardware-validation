# J615 internal panel and brightness

The [J615 report](https://github.com/aurora-silicon/linux/pull/2360#issuecomment-7459828987)
covers Linux #2360 head cbec33aa987ba1878c22e857ecc4259e1070b5e0
in a one-shot trial with main 2cfb530a and #2402. Both DCPs bound
and the internal panel lit after wake. Three requested brightness
levels matched the reported actual levels. No units failed.
The report identifies the HID and Wi-Fi messages as also present
on production and records restoration to the saved default boot.
