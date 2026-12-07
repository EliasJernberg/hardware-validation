# Debian #61 Mesa compatibility checks on K114s and J615

The native aarch64 source checks ran at exact head `19a996c6a214f3702338b9b4cb370e40041b82cf` on K114s (T6050) and J615 (T8122). Both machines used `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` and completed the checks without a reboot.

Shell syntax and Python byte-compilation passed on both machines. The focused Flatpak GL naming, FEX provider mount, and Edge checks passed 20 cases, with three skipped for Debian packaging tools and GnuPG. Each full test run passed 255 tests, skipped 17, and validated all 61 package recipes.

The runs exercised the compatibility logic at the refreshed Mesa source pin. An installed Debian package upgrade was outside their scope.

[Exact-head native validation](https://github.com/aurora-silicon/debian-aurora/pull/61#issuecomment-7489229569)
