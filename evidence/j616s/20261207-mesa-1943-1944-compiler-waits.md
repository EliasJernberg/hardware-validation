# J616s Mesa #1943 and #1944 compiler and Vulkan smoke reports

The author reports testing both submissions on J616s (Apple M4 Pro) with a release Meson build and assertions enabled. Each PR reports the same broad Asahi suite totals, so the numbers are recorded once.

| PR | Reported evidence |
| --- | --- |
| [Mesa #1943](https://github.com/aurora-silicon/mesa/pull/1943), `b9d262ad8a569fca156becad023cbad2a298fa7d` | 14/14 MRT terminal-tail compiler tests. The fixture with six render targets required scratch. |
| [Mesa #1944](https://github.com/aurora-silicon/mesa/pull/1944), `2491a6c164d0e9718bad28c474f2e62df96f8168` | The bittest compiler fixture packs both select variants with three waits from distinct register operands. |

Reported Asahi suite totals were 267 passes, zero failures and two skips. The reported live Vulkan bounds and descriptor smoke had zero failures. The PR text does not provide an independently checkable installed build ID, a live terminal-MRT output comparison, or a live bittest case with separate pending writers for each half of one register. The [#1944 review](https://github.com/aurora-silicon/mesa/pull/1944#pullrequestreview-6211356730) records a remaining carrier-ordering failure in the focused source check.
