# Linux #4919 J616c display firmware handoff

- PR revision: `23d7f9c97ea6d3edb7676971ac9eea5f56df188c`.
- Build: author reports NixOS `7.3.0-j616c-nixos` carrying the same DCP header change and an Aura handoff with the companion patch.
- Result: J616c handed off 26B131 display firmware and ran the Wayland desktop. The author also reports 26B123 working on the internal panel and external 4K60 DisplayPort.
- Scope: patch-equivalent hardware report. Standalone compilation at the PR revision and exact running kernel identity were still pending in the source report.
- Source: https://github.com/aurora-silicon/linux/pull/4919
