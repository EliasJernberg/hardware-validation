# Mesa #1852 Gallium combined-overlay query smoke on J413

The Fedora 45 combined Mesa overlay `72da316089b5` loaded on J413 using kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. The two query files match Mesa #1852 head `226138d4cee195f090c652b77acef48575613148`. The GLES 3.2 probe passed 16/16 empty-slot cases and 16/16 flushed queries, with zero GL errors and zero GPU fault delta.

[Native test receipt](https://github.com/aurora-silicon/mesa/pull/1852#issuecomment-7453341133)
