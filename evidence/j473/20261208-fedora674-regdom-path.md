# J473 Fedora 45 Wi-Fi regulatory path activation

The contributor reports testing Fedora #674 source `163e9a29ef6c8a39dcc3d7d2d2f445d5397686ac` on J473 with Fedora 45 and systemd 262.2. A symlink path watch missed atomic replacement. A regular-file control and the parent-directory watcher both fired. The parent-directory watcher passed first application from 00 to AU, preservation of an already configured country, and rollback to 00.

The host timezone and saved boot remained unchanged and the transient units were removed. The rebuilt Fedora 45 RPM contained the updated path unit. Normal RPM installation and udev or boot activation remain untested in this report.

[Contributor report](https://github.com/aurora-silicon/fedora-aurora/pull/674#issuecomment-7491405497)
