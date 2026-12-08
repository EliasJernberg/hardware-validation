# speakerguardd #374 silent native packaging verification

GX-ROWS tested exact `96e781bf5f9d255c6b2e910c8ad4ce84ac1e3fff` on J473 (T8112) and J316s (T6000) using a native aarch64 source archive (SHA-256 prefix `10558147b0c5`). Both machines passed syntax compilation for four scripts and all 150 packaging upgrade tests. There was no reboot or speaker playback. The recorded result covers packaging and syntax. A fresh installation remains a separate check. [Exact native receipt](https://github.com/aurora-silicon/speakerguardd/pull/374#issuecomment-7533902319)
