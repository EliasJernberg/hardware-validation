# Fedora #661 silent jack-switch checks on J615 and K114s

Fedora #661 head `39a2fdc185c85baf4f740721c6582470104a56a0` packages the jack-switch fix from asahi-audio `d99f45c83a3cfe87ea2c263119af0c2a8bbde670`. These checks used Edge kernel `7.3.0-f5f6446c0265`, WirePlumber 0.5.19 and PipeWire 1.6.11. Both were silent and required no reboot.

| Mac | Stock | Temporary source override |
| --- | --- | --- |
| J615 M3 Air | Four jack-switch Lua errors in two HiFi/off cycles with aurora-audio 4.1-22. | Same two cycles with the exact patched Lua and configuration. The observed node count moved 3 to 1 each time. Zero jack-switch errors. Sink remained muted and the user override was removed. |
| K114s M5 Pro | Four jack-switch Lua errors with aurora-audio 4.1-19. | The final exact-Lua check logged zero WirePlumber errors. The capture includes PipeWire resource-ID errors and does not independently confirm the profile transitions. Stock WirePlumber was restored active and the speaker mux read Secondary. |

The J615 result covers removed-node handling with the packaged patch applied as a source override. Physical unplug and re-plug with the installed RPM remains open.

[J615 report and packaging scope](https://github.com/aurora-silicon/fedora-aurora/pull/661) · [K114s report](https://github.com/aurora-silicon/fedora-aurora/pull/661#issuecomment-7458340742)
