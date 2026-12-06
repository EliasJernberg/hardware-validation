# Linux #4918 J616c GPU warm restart

- PR revision: `955fb3d573a387166f08fd1fd43d51ab435ae243`.
- Target: J616c M4 Max with the 40-core GPU and 26B123 GPU firmware.
- Author-reported result: repeated lid-close deep-sleep cycles completed GPU sleep preparation and warm restart, with the internal panel alone and with a docked 4K60 DisplayPort monitor. The Wayland desktop and Vulkan and compute workloads continued after wake.
- Scope: the report does not name the running kernel source SHA or give cycle totals. This records author-reported feature coverage.
- Source: https://github.com/aurora-silicon/linux/pull/4918
