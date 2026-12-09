# Mesa #2191 three-host FP16 Vulkan overlay

J700, J473 and J316s tested the Fedora 45 overlay built from `c7895f33bd33c2b58e9bf7226c339cc41dca1791`. Normal and spill-enabled runs passed on all three hosts and recorded no new GPU faults. J700 reported FP16 flush-to-zero support, while J473 and J316s kept it disabled. These observations apply to the overlay and the tested Vulkan workload. Tainted evidence: no. [Test report](https://github.com/aurora-silicon/mesa/pull/2191#issuecomment-7540163801), [overlay build](https://github.com/aurora-silicon/mesa/actions/runs/48226317180)
