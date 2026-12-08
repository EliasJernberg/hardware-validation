# Linux #5162 J616s cold PCIe hibernation restore

J616s (T6040, 26.6.2 firmware) ran exact
`9a9f11facc668540412d7c65f9defe24d83e993c`. The owner booted the resume
kernel with the GPIO module disabled to exercise cold internal PCIe
ports, then restored the hibernation image in reboot mode.

Both internal bridges restored. Wi-Fi returned with IPv4 and zero ping
loss, Bluetooth bound, and the SD reader returned to D0 at 5 GT/s x1.
The trial returned 0 and had no endpoint restore errors `-19` or `-22`.
The session stayed up for 357 seconds after resume. This is a forced-cold
test of the restoration path.

[J616s verification](https://github.com/aurora-silicon/linux/pull/5162)
