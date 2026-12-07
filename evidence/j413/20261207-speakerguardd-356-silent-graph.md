# Speakerguardd #356 J413 silent graph verification

The contributor reports an exact-head isolated run at e6a5a25ed8c5ff1410ee7c49b36d08389c635001 on J413 (M2, Linux 7.3.0, PipeWire 1.6.11, WirePlumber 0.5.19). It loaded the installed SGV2 plugins against the provisioned data, with null sinks replacing hardware adapters and hardware monitors disabled.

One named speaker sink and the expected default appeared in stereo and spatial modes. The spatial case exposed 12 channels, and the remembered default migrated to the shared voicing name. The J413 session unit run reported 397 tests with one skip. This receipt covers silent graph verification. Live speaker playback and hardware PCM verification remain separate.

[Exact-head contributor receipt](https://github.com/aurora-silicon/speakerguardd/pull/356#issuecomment-7462391360)
