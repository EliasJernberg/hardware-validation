# Linux #4716 internal display regression on GXB13

- PR head `b6131d5a38038c15fce2afac0db640383725abb9`. Matched-DTB guarded one-shots used composite `67f44104a84ffd02` from [cloud build 48182082282](https://github.com/aurora-silicon/cloud-build/actions/runs/48182082282). The composite matches the PR's sole changed file byte-for-byte per the receipt.
- J616s (T6040), J700 (T8140) and J413 (T8112) kept the internal panel active across PMU RTC s2idle with zero trial warnings or oops. J616s and J700 passed all three glmark2 runs. DCP bound 3/3 on J616s and 2/2 on J700 with no handoff errors. [Test receipt](https://github.com/aurora-silicon/linux/pull/4716#issuecomment-7537687890)
- This row covers internal display regression. J713 USB-C HDR exercised GNOME and Sway separately. [J713 receipt](https://github.com/aurora-silicon/linux/pull/4716#issuecomment-7537574419)
