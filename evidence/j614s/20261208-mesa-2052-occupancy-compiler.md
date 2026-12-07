# Mesa #2052 compiler validation on J614s

The author reports a native build on a 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) at 833bdb125d8ef82898bd0ad26ef5ca982b897d22. The Asahi suite reported 335 passes and 3 skips. The synthetic texture-compute and fragment shaders reached their next register occupancy tiers. The buffer-only compute control kept its initial schedule.

The offline G17P corpus compiled 630/630 shaders. Two texture-compute shaders gained one occupancy tier, with zero drops or added spills or scratch across the corpus. This receipt covers native compiler execution and offline compilation. GPU workload timing was outside the run.

[Author report](https://github.com/aurora-silicon/mesa/pull/2052)
