# M4 Mac mini installer APFS journal tests

The [M4 Mac mini report](https://github.com/aurora-silicon/aurora-installer/pull/356#issuecomment-7461681640)
identifies installer #356 head efd4d6f4ff1a9e49413ab97c6f78d1caee578fe9
on Mac16,10 with macOS 27.3, Swift 6.4.2 and APFS. Preparation
tests passed 25/25 and executor tests passed 33/33. They exercised
real APFS locking, fsync, exclusive rename and interrupted journal
retirement. The full macOS suite exited successfully. Live internal
partition creation, removal and reinstallation were outside the run.
