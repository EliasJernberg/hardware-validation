# J804 N1 Wi-Fi and Bluetooth trial

The Linux #4550 author booted a J804 MacBook Pro with the DTB compiled from
exact source `9c9cb434b126fd5d87798473d8aa19ce8fedb8b8` and reported these
results on Fedora Aurora `7.3.0-53.fc45.aurora.aarch64`.

- APCIE exposed all three N1 functions and the control driver reached the
  firmware endpoint. The author reported zero PCIe or DART errors.
- Wi-Fi scanned 16 networks and associated to a 5 GHz WPA access point.
- The Bluetooth controller registered and started. The report covers controller
  startup. Pairing and Bluetooth traffic were outside its scope.
- The report covers the exact board DTB. It identifies the running kernel by
  release string and supplies no kernel source SHA.

[Author's J804 trial and DTB validation](https://github.com/aurora-silicon/linux/pull/4550)
