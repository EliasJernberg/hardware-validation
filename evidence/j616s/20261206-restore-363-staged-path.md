# Installer #363 restore tool packaging on j616s

Core ran the exact installer head `d10e36861ea4258693bb955fa3443c35fb27780f` as a zero-reboot arm64 staging test on the saved `f5f6446c0265` kernel. The restore tool installed the moved `asahi_firmware/apfs_ro.py` and imported it from the checkout. The test report counted 47 cases including 17 skips. SELinux remained Enforcing with zero failed units, and staging was cleaned up. This covers the checkout and installed tool paths. The paired Recovery workflow remains tracked separately.

[Exact native report](https://github.com/aurora-silicon/aurora-installer/pull/363#issuecomment-7447954256) · [Paired Recovery tracking](https://github.com/aurora-silicon/aurora-installer/issues/271)
