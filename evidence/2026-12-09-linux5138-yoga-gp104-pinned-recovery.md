# Linux #5138 GTX 1080 devfreq and pinned pstate

The exact `83af37c241dbc01c9859b367b7b72b20884770f0` Nouveau change was
tested on a Lenovo Yoga running x86 Arch 7.3.6 with a GTX 1080 eGPU over
USB4. The 10-minute devfreq ALU load averaged 3122 GFLOPS and 1597 MHz.
Steady readings were 77–80 °C. Two cold-start samples reached 83 °C at
10–14 seconds while the fan ramped, with zero samples at the limit after
that.

The 300-second pinned run averaged 3166 GFLOPS at 1595–1645 MHz without a
sample at 83 °C. The clock returned to 1721 MHz about five seconds after
the load. The lane reported the pre-existing IRQ storm before and after
the module swap. This result covers the Nouveau clock path on GP104.

[Exact devfreq and pinned results](https://github.com/aurora-silicon/linux/pull/5138)
