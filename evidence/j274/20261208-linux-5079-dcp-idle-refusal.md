# Linux #5079 on J274

The contributor reported testing the DCP idle-refusal fix on a J274 Mac mini with macOS 27.2 firmware and HDMI at 1920×1200 at 60 Hz. Before the fix, a second idle request after the first timeout crashed the DCP and left HDMI dark. With the fix, the DCP remained alive, the refusal path restored the display, and a five-second s2idle trial returned with HDMI connected.

The report pins the host and mutation tests to `f6231de2b7fb3ee8bbcb6362b5357be14db51ef2` and reports 22/22 passing. It does not separately identify the booted hardware-test kernel revision or Aura version.

[Contributor's hardware report](https://github.com/aurora-silicon/linux/pull/5079)
