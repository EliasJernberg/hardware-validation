# Linux #5155 native DCP endpoint and KUnit checks

- PR https://github.com/aurora-silicon/linux/pull/5155
- Exact head `9736dfebc4c1c6b81041b5cdf56680b3ff5e3fe8`, single-PR cloud build 48069603317, kernel SHA-256 prefix `dee070b6ba20`. The artifact checksum manifest passed.
- GX-ROWS ran matched-DTB guarded one-shot boots on 2026-12-09 AEDT. Tainted evidence: no.

| Mac | SoC | Boot | Display and endpoint startup | Native KUnit |
| --- | --- | --- | --- | --- |
| J700, MacBook Neo | T8140 | 31 s | Internal eDP connected and enabled; DCP and HDCP/AFK endpoints started | Both `dcp-hdcp-test` and `dcp-hdcp-wire-test` loaded with status 0 |
| J615, MacBook Air 15-inch M3 | T8122 | 33 s | Internal eDP connected and enabled; DCP and HDCP/AFK endpoints started | Both `dcp-hdcp-test` and `dcp-hdcp-wire-test` loaded with status 0 |

Both one-shots reported zero oops or warnings. Both returned to the saved kernel with zero failed units. This receipt covers endpoint startup and the native KUnit module loads.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/linux/pull/5155#issuecomment-7522392217)
