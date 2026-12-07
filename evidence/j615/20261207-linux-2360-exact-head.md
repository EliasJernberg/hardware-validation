# J615 internal panel and brightness at #2360 exact head

The [J615 report](https://github.com/aurora-silicon/linux/pull/2360#issuecomment-7467144931)
covers Linux #2360 at its exact head e4964f44bfb0ee8082e84fb6b21864aed6db1f98
(contains main 5afe919c, no other patches) in a one-shot trial on the
default command line with the live Stage 2. Both DCPs bound and the
internal panel started. Four requested brightness levels matched the
reported actual levels, with eight DCP brightness messages. One 12 s
s2idle succeeded with the panel still enabled. No units failed. The HID
message and the single power-profiles AVC also appear on production.
The Mac was restored to the saved default boot.

DTB scope: the one-shot retained the installed Stage 2 image and its J615
DTB (SHA-256 prefix `7ed539d56c8ae019`). The two J615 DTBs from the
[exact cloud build](https://github.com/aurora-silicon/cloud-build/actions/runs/47701271527)
have prefixes `523923701689b047` and `5094172a4e70f391`. This result
covers the exact kernel paired with the installed Stage 2 DTB. The
matched-DTB qualification remains pending.

## Matched-DTB repeat (2026-12-07)

The [matched-DTB repeat](https://github.com/aurora-silicon/linux/pull/2360#issuecomment-7467561569)
re-ran the exact-head `e4964f44bfb0ee8082e84fb6b21864aed6db1f98` kernel
(`vmlinuz-7.3.0+` SHA-256 `93bdbbdc142a9240`) with `compose3.py` replacing
the live J615 DTB (`7ed539d56c8ae019`) by the exact-head `./apple/t8122-j615.dtb`
(`523923701689b047`, candidate Stage 2 `36d9489ae734`, runtime `/sys/firmware/fdt`
SHA-256 `cba6aa652ae00a29`). Panel start (`display_not_started=0`, 2 DCPs bound,
`eDP-1` enabled), brightness sweep (`50/250/500/300` exact, 8 DCP messages),
12 s `rtc1` s2idle (`rc=0`, `success_delta=1`, `eDP-1` enabled, `bl=300`), and
smoke (`0` failed units, `Enforcing`) all passed; restored to saved `f5f6446c`
and unstaged.

The [matched-DTB follow-up](20261207-linux-2360-matched-dtb.md) passed on the same head.
