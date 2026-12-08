# Linux #5214 J413 deep sleep with Wake-on-WLAN

MAC-J413 tested exact tree `55e4eaf7b5fa45d5a5f9d3014a74b7e62c097512` (main `d781b827` plus the PR's DT change) on J413, using the default kernel command line and fw27 DTB. With Wake-on-WLAN armed and checked for each cycle, all 150 relayed deep sleeps resumed without a reset. Firmware was retained on 149 cycles and reloaded on one. Both separate deep-sleep magic-packet wake checks passed in 3–6 seconds, with wake source `SMC.OutboxNotEmpty`. [Native receipt in PR](https://github.com/aurora-silicon/linux/pull/5214)

Linux landed the tested PR head as the second parent of `cda07268fb85c881d4e12f4ca02a23e4c5461790`. The sole changed J413 DT blob matches the tested head. The recorded native test used the PR tree. [Landing commit](https://github.com/aurora-silicon/linux/commit/cda07268fb85c881d4e12f4ca02a23e4c5461790)
