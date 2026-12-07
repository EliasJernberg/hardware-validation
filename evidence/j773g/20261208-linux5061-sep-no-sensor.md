# J773g SEP without an onboard biometric sensor

The contributor reports J773g booted Linux `b4f1d78fb4b734552fdb56c7f275cb78c7024ee1` with the SEP no-biometric-sensor property. The SPI fingerprint device stayed disabled, no SEP biometric node was published, and the diagnosis changed from not-ready with ten failures to absent with zero failures.

The report records 12 SEP endpoints, working hardware random reads and trusted-key creation, 101/101 SEP KUnit cases, and one successful deep-sleep wake with the sensor still absent.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5061)
