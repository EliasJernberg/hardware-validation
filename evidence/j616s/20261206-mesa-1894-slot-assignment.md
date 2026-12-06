# J616s M4 Pro (AGX3C) Mesa slot-assignment regression

The contributor tested overlay `596a1718d719` against the saved Linux
`f5f6446c0265` kernel. The changed production file
`src/asahi/compiler/agx3_slot_core.c` has the same Git blob
(`a5c3340b044751ac55bb5b44e78bdc3e786989bf`) in the overlay and in
Mesa PR head `90a3256c952bf3e3b98ae487a3c55ad20f95c4a4`.

- Vulkan fill/copy matched 4,096 of 4,096 words.
- The GLES 3 structured control-flow draw returned RGBA (50, 90, 130, 255).
- The kernel log showed zero new errors and GPU faults. SELinux was
  Enforcing and zero units failed. The test ran without a reboot.

[Contributor's hardware report](https://github.com/aurora-silicon/mesa/pull/1894#issuecomment-7455564882)
