# Hardware JPEG encode and decode on J613

Tested on a 13-inch M3 MacBook Air (`j613`, T8122, OS/system firmware 27.2 / `26B123`) running upstream `linux` `f60af8d4def3` (`7.3.0-1-56.202612052251-ARCH`, includes merged `#4409`) and Aura `1.0.0b19-80-g14c22a91` on the default kernel command line.

Both `apple-jpeg` engines (`299000000.jpeg` and `299008000.jpeg`, `HWREV 0xf0008`) expose both V4L2 M2M encode (`apple-jpeg`) and decode (`apple-jpeg-dec`) nodes and passed 24/24 round-trip encode + decode tests across `640x480`, `1280x720`, `1920x1080`, and `3840x2160` in `NV12`, `NV16`, and `NV24`:

- Source vs hardware decode luma PSNR: `51.41 dB` (`640x480`), `52.32 dB` (`1280x720`), `54.21 dB` (`1920x1080`), `56.71 dB` (`3840x2160`)
- Software `ffmpeg` reference decode vs hardware decode luma MAE: `0.0000` (`99.99 dB`, bit-exact) across `1280x720`, `1920x1080`, and `3840x2160`, and `0.0004` (`82.29 dB`) at `640x480`
- Both engines cleanly returned to runtime PM `suspended` after work with `0` JPEG, IOMMU, or kernel faults

Follow-up decode power-management and unbind verification across `s2idle` and `deep` sleep is also recorded in [20261207-linux-4812-jpeg-pm.md](20261207-linux-4812-jpeg-pm.md) (`linux#4812`).
