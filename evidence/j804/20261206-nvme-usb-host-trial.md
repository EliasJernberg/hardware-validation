# J804 internal NVMe and USB host trial

The Linux #4373 author tested source `8d48bf665cb8ddd234aeb29b5e4b9fc51b7d79fb`
on a J804 M6 MacBook Pro. The internal NVMe exposed its namespaces and mounted
root, boot and EFI. All three xHCI hosts probed and exposed six USB buses. The
author reported 12 online CPU cores and zero failed units.

The rebased source `73f04fb47f60702458372e851985f3abd5f24cf0` has identical
board DTS edit lines. Both DTBs compiled and the relevant device identifiers
and register windows matched. The native observation used the earlier source.
USB3 traffic, Type-C orientation and mode switching were outside the trial.

[Author's J804 NVMe and USB host report](https://github.com/aurora-silicon/linux/pull/4373)
