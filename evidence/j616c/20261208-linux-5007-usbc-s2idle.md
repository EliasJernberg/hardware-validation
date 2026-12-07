# Linux #5007 USB-C wake from s2idle on J616c

The contributor tested the device tree at PR head 035e3bbd90cc818c74771608ff45dfa4fef69aa6 on a 16-inch MacBook Pro M4 Max (J616c, T6041), built on 403bd959de38 and booted with a kernel carrying Linux #5003.

With the baseline device tree, plugging the Thunderbolt 5 dock into the right port left the closed laptop suspended. With the PR device tree, all three USB-C controllers exposed wakeup enabled. The right-port dock woke the laptop from s2idle in one tested run, then drove a 3840×2160 display at 60 Hz with the lid shut. A charger on the left-front port woke the laptop in two runs. In the unattended run, it returned to sleep 29 seconds later.

With the dock attached and the lid open, two of three suspends held until a keyboard woke them. One woke after about two seconds and its wake source was missed. Deep sleep, J614c, the left-rear port and unplugging a cable while suspended were outside the test.

[Exact-head contributor report](https://github.com/aurora-silicon/linux/pull/5007)
