# Linux #4667 DTB-only smoke on j616s

The exact `d7bdd21a9f692ac7ed87edd3e86da05cced73132` DTB was tested over the signed Edge kernel in a guarded, DTB-only boot. Wi-Fi connectivity, display and GPU smoke, and RTC-woken s2idle passed. The report records no new kernel errors and a verified return to stock. This row covers preservation smoke on this board.

[Two-board test receipt](https://github.com/aurora-silicon/linux/pull/4667#issuecomment-7450841199)
