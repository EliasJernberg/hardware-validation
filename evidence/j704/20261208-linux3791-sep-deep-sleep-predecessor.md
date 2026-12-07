# Linux #3791 predecessor validation on J704

The contributor reported J704 (M5 MacBook Pro) SEP and deep sleep validation at `96b26cf9`, described as a clean rebase of `ba75aa3d` with the same patch. SEP reached ready with 12 endpoints and hardware RNG. Ten coprocessors stopped for deep sleep. Keyboard wake succeeded, with one boot-object resume, no spurious wakes, and recovery of Wi-Fi PCIe, GPU and desktop.

The test covers the contributor's predecessor kernel. External display hotplug across deep sleep was outside this run, and the later reviewed head was `cb2cb83078a7fadcda44e65b27f5b8c35b50df1b`.

[Contributor's hardware report](https://github.com/aurora-silicon/linux/pull/3791)
