# ALARM #596 firstboot packages on J615 and J413

The contributor tested the four CI packages from artifact 16030850266, built at c416be8b6537fd8adc8d8b81f99720d3b2144a2c. On both the J615 M3 Air and J413 M2 Air, package metadata, recovery-key units, Python and shell syntax, and native command help passed against isolated package contents. SEP devices were present, scoped SELinux denials were zero, and the saved boot was unchanged.

The reviewer matched all four package hashes to the contributor report. This evidence covers isolated package acceptance. An encrypted first boot using a complete ALARM image was outside the test.

[Contributor hardware report](https://github.com/aurora-silicon/alarm-aurora/pull/596#issuecomment-7485810295)
