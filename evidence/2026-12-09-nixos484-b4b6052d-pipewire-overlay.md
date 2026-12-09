# NixOS #484 J713 and J316s PipeWire overlay checks

GX-ROWS verified exact `b4b6052db037b7516c57e024e12d9398b02b6230` on J713 (T8132, boot `af921e34`) and J316s (T6000, boot `3ac2f276`). Both native aarch64 runs checked the three patch files, their order in the overlay, and all 51 PipeWire and repository basic tests. The runs were silent and required no reboot. This row covers overlay and host-test behavior. The built Nix package and live audio graph remain separate. [Native overlay report](https://github.com/aurora-silicon/nixos-aurora/pull/484#issuecomment-7535598718)
