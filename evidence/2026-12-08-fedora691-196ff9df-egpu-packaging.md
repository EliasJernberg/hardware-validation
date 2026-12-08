# Fedora Aurora #691 native eGPU package tests on J473 and J616s

GX-ROWS tested `196ff9df3b664dc67af76d26ef790bf115da29ad` on
native ARM64 Fedora 45, with Linux
`7.3.0-669c36d9743b-47910677095.1-aurora-edge` on both Macs.
Python compilation and `sources.json` parsing passed. The NVIDIA eGPU
package suite passed all four tests on J473 (T8112) and J616s (T6040),
in 0.001 seconds on each Mac.

The fixtures covered package metadata, `dkms.conf` and the 16 KiB
subpage patches. The read-only runs did not install RPMs, build DKMS
modules or attach a physical NVIDIA eGPU.

[Exact-head native packaging receipt](https://github.com/aurora-silicon/fedora-aurora/pull/691#issuecomment-7511412358)
