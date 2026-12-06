# J313 Mesa queued-buffer-copy trial

The [Mesa #1947 author](https://github.com/aurora-silicon/mesa/pull/1947)
reports testing head f27f2c268533f13d7fdba995b729a59fb7896e92 against
base eae5e1a3ca5.

The queued-copy test passed all eight cases on both arms. The CTS
comparison recorded 628 passes on each arm with no differences, new
GPU errors or failed units. This board uses the unchanged copy path.
