# Mesa #2139 GP104 viewport and scissor count changes

The exact driver `333cf017f684fef55166075d01bac97851ec8435` ran on a
GTX 1080 eGPU over USB4 on the Lenovo Yoga x86 host. The target fixed
all 44 dEQP-VK viewport and scissor count-increase cases that failed on
the preceding driver overlay.

The 16,115-case Vulkan mustpass shard went from 6,521 passes and six
failures to 6,522 passes and five failures. The 9,588 unsupported cases
were unchanged, and only one result differed in the paired case files.

[Exact candidate GP104 verification](https://github.com/aurora-silicon/mesa/pull/2139)
