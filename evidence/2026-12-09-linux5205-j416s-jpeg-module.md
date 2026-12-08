# Linux #5205 J416s JPEG module

The contributor tested both Apple JPEG engines on J416s (T6020, OS firmware 13.5) using a locally built replacement module on the running Linux `751cc91c4dec` kernel. The contributor reports the five changed source files are byte-identical to PR head `982aa72854a26ed5c1cea2c26094ef96c0e98c06`. The stock module refused both engines with unsupported HWREV. Both bound with the candidate module.

On both engines 13 baseline JPEGs decoded within one value per plane of FFmpeg. The progressive and unsupported sampling controls were refused. Five hardware encode fixtures measured 39.91 to 40.34 dB luma PSNR, and hardware decoding of each encoded output again matched FFmpeg within one unit per plane. Both engines returned to runtime suspend. The contributor reported zero failed units and no additional JPEG, DART or IOMMU messages after probe.

This is a module-swap result for T6020. Full candidate kernel boot and T6021/T6022 testing are outstanding in the contributor's record. [Contributor setup and results](https://github.com/aurora-silicon/linux/pull/5205)
