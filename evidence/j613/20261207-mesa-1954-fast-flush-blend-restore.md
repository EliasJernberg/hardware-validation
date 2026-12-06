# J613 generic fast-flush blend restore

The [Mesa #1954 author](https://github.com/aurora-silicon/mesa/pull/1954)
reports testing head f0b7040c1b55df42b1123428120b24772082aa40 on
J613 M3 with the exact Mesa Vulkan overlay. The red-to-green-to-red
sequence switched between indexed and non-indexed draws and forced
a slow-path root reuse. All five readbacks returned the expected red
at the replacement head. All five returned stale green at 72dfcfae.
Other dynamic-state controls passed, and the report recorded no new
GPU or IOMMU faults.
