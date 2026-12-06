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
