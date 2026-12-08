# Linux #5205 matched-DTB JPEG non-regression

GX-ROWS booted exact `982aa72854a26ed5c1cea2c26094ef96c0e98c06` in guarded native one-shots using cloud-build `48151830525` and the matching DTB on each Mac.

| Mac | JPEG probe | Trial boot | Saved return |
| --- | --- | --- | --- |
| J700 (T8140) | Both engines bound at HWREV 0x110000 and registered V4L2 nodes | 9ef1ba12 | 7c58796f |
| J616s (T6040) | Both engines bound at HWREV 0x100008 and registered V4L2 nodes | 20a6c253 | 226865bc |

Both reported zero JPEG errors, kernel errors, oops or warnings, and failed units. SELinux remained enforcing and both saved returns cleared the trial marker. The one-shots cover non-regression on T8140 and T6040. The J416s T6020 module result is recorded separately. [Native receipt](https://github.com/aurora-silicon/linux/pull/5205#issuecomment-7533239046) [J416s module result](2026-12-09-linux5205-j416s-jpeg-module.md)
