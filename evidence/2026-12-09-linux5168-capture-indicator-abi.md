# Linux #5168 per-device capture indicator ABI

MIC-HQ-PRONEO ran the same one-shot ABI kit on J616s, J700 and K114s. The recorded kit source was `99cf634e7b2c50e701c42904fb47c2e6dd927218` on microphone indicator base `de4e35e7`, with each Mac's matching DTB and saved entry restored afterward.

- J616s and J700 reported kernel indicator ownership on both built-in microphone PCMs and the ISP camera. K114s reported it on its built-in microphone PCM and ISP camera. The reported negative controls covered unrelated audio and video nodes, including external USB audio on K114s. ALSA kept `pcm_class` and the tested udev property matched the device attribute.
- The microphone smoke passed panel-off start refusal and s2idle indicator re-presentation on all three Macs.
- The tested ABI commit and the public ABI commit `9fb09b41` have the same stable patch ID. Eight of the nine runtime files touched by the ABI commit are byte-identical between the tested kit and approved PR head `3af7980f`. The remaining runtime difference is the upstream microphone deferred-close fix in the updated parent. The two topic commits after `9fb09b41` change only the ABI documentation. The native measurements apply to the tested combination.

[Exact J616s owner report](https://github.com/aurora-silicon/linux/pull/5168#issuecomment-7520280482) · [Exact J700 owner report](https://github.com/aurora-silicon/linux/pull/5168#issuecomment-7520393584) · [Exact K114s owner report](https://github.com/aurora-silicon/linux/pull/5168#issuecomment-7521622780) · [Approved PR head](https://github.com/aurora-silicon/linux/pull/5168#pullrequestreview-6244071035)
