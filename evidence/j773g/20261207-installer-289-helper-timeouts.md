# J773g Installer #289 helper timeout validation

The [native report](https://github.com/aurora-silicon/aurora-installer/pull/289#issuecomment-7462507524) identifies installer head `71913a44f25ed79b5ed47705915959a102a9c374` on an M4 Mac mini (Mac16,10, macOS 27.3, Swift 6.4).

InstallerJobTests passed 25 of 25 in each of the debug and release builds. The native XPC probe observed an immediate refusal for a missing privileged service and `helperUnresponsive` for the stalled anonymous service. The job observer completed after 20 consecutive timeouts while running and returned unavailable after nine connection refusals.

The trial used an anonymous XPC listener for the stall and did not install the privileged helper or perform a real APFS shrink.
