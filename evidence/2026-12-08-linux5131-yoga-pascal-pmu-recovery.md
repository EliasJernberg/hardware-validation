# Linux #5131 Pascal PMU recovery on Lenovo Yoga

EGPU-DESKTOP tested source `59acb65eed766b54c166dfcae9627026fc6926ab`
in a combined Nouveau module on the Lenovo Yoga (x86_64 Arch Linux
`7.3.6-arch1-2`) with a GTX 1080 USB4 eGPU. When the module recovered
the stopped PMU, the fan went from 0 to 1,132 RPM and the temperature
fell from 81 °C to 64 °C in 30 seconds. Reclocking returned and the
PCIe link remained Gen3 x4.

The operator also reported a successful cool driver reload. These
two results are physical GTX 1080 coverage on an x86_64 host.

[Exact-head hardware verification](https://github.com/aurora-silicon/linux/pull/5131)
