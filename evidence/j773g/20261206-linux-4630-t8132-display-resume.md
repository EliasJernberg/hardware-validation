# Linux #4630 external display resume on J773g T8132

The tester reported a guarded J773g boot of Linux `d8b58edd9cb8b6ff1b09fe14669b934985ef79ea` (`7.3.0-j773g-4630-d8b58edd+`, tree `d7e26677959ed8da14342e805be51bc4043b64a7`). Both external DCP endpoints probed. DP-3 had a connected, enabled 3840x2160 display and a 384-byte EDID before and after a 20-second deep sleep. The test resumed in the same boot with `rtcwake` returning 0, no deferred devices and no failed systemd units. Borealis stress passed 8/8, both post-resume CRC checks were valid, and GPU health reported zero failures or recoveries across 268,621 jobs. The tester confirmed stock kernel restoration and cleanup. Trial kernel taint flags were reported as 4.

The ELD-cache and audio notification symbols were present. This board's device tree exposes no ALSA DCP soundcard, so the live display and resume pass leaves ALSA ELD readout and monitor-name behavior during sink swaps to a wired T8132 platform.

[Exact-head hardware report](https://github.com/aurora-silicon/linux/pull/4630#issuecomment-7448580936)
