# ALARM #543 Limine and #544 early KMS on J714s

The contributor reports successful J714s tests on the original package heads. Both branches were later forward-merged. The results below apply to the stated original heads.

| PR and tested head | Reported result |
| --- | --- |
| [#543](https://github.com/aurora-silicon/alarm-aurora/pull/543) `75c31a91a03dba296fb8e9f915a7a7c10bc6eee5` | After the Omarchy Limine UKI takeover, `mkinitcpio -P` and `limine-update` preserved Omarchy's configuration. The system booted with 18 CPUs online and zero failed units. |
| [#544](https://github.com/aurora-silicon/alarm-aurora/pull/544) `68680ff2144dbd41ed0cf2d21756a86341c33c75` | The rebuilt initramfs and Limine UKI included `sn201202x` and `atc-t6050-dp`. The modules loaded after reboot with 18 CPUs online and zero failed units. An attached external display during a 25-second encrypted-root unlock pause remains untested. |

The new forward-merged revisions are `075dfd4be92c570f494a59abb56e504ed34f33c7` and `8dedafe4c84cb6727592add1344f433f919ef1e0` respectively.
