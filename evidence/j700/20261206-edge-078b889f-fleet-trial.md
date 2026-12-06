# Corrected Edge fleet trial on the MacBook Neo

The guarded trial for cut `c12060957-078b889f` booted exact kernel `078b889fe0b2060d21d1af95bccd7807032b7329` with developer Stage 2 `be655e8e3eb9`. It reported SELinux Enforcing, zero failed units, passing GPU smoke and Wi-Fi, and one successful 20-second s2idle round trip with no failed entry. The saved `f5f6446c0265` boot was restored with `boot_success=1`, no next entry, and no trial marker. The owner released the lease. This fifth pass allowed the dated fleet tag while `PROMOTE=0` kept the saved defaults.

[Dated five-device fleet result](https://github.com/aurora-silicon/linux/releases/tag/aurora-edge-20261205-2300)
