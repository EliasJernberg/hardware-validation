# Linux #5221 host-test workflow checks

GX-ROWS tested exact `acfcfa2f851edf056b87835c68e6672a54710ea0` natively on aarch64 on J316s (T6000, boot `3ac2f276`) and J713 (T8132, boot `af921e34`). Each run parsed all seven workflow YAML files and confirmed the `host-tests` job timeout is 40 minutes. This row covers workflow parsing and the timeout setting. [Native workflow receipt](https://github.com/aurora-silicon/linux/pull/5221#issuecomment-7534505675)
