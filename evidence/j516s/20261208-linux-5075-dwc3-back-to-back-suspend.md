# Linux #5075 on J516s

The contributor reported testing Linux `7ad15154c97eb394974cdf4ea26144291c91594d` (`7.3.0-m3dwc3+`) on J516s (T6030 M3 Pro) with Aura `1.0.0b17-gf52d8324`. The `dwc3_apple_state` KUnit suite passed 7/7.

Five consecutive two-second s2idle cycles with `s2idle_stop=1` passed with zero `-EBUSY` refusals. The four retries were admitted 18.7, 21.8, 19.2 and 23.0 ms after the previous suspend exit, within the 250 ms delayed-start window. All 17 USB devices remained present, with no DWC3, DART or xHCI warnings or errors reported. The contributor also reported that overlapping suspend requests were refused during active xHCI teardown and that xHCI restarted cleanly afterward. The stock `7.3.0-f3822` kernel was restored.

This trial exercises the DWC3 delayed-start fix. Wi-Fi D3 entry is tracked separately in Linux #5069.

[Contributor's exact-head hardware report](https://github.com/aurora-silicon/linux/pull/5075)
