# Linux #4666 Centauri join cancellation on J716c

On J716c, the contributor booted a kernel at exact `91a9489f2aedd6efacb60d5cd9bc125b17cf66e5`. Automatic iwd and NetworkManager Wi-Fi connected on two cold boots, with five gateway pings passing on each boot. Four mid-join cancellation timings all left the interface disconnected, and immediate reconnect passed five gateway pings after each cancellation. The reporter found no stale association, failed units or competing-supplicant warning.

This run covers T6050. The non-T6050 Centauri path remains outside the row.

[Contributor exact-head result](https://github.com/aurora-silicon/linux/pull/4666)
