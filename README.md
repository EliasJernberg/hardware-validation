# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

## Quick links

Series: [M1](Series/M1.md) · [M2](Series/M2.md) · [M3](Series/M3.md) · [M4](Series/M4.md) · [M5](Series/M5.md) · [M6](Series/M6.md) · [A18 Pro](Series/A18-Pro.md)

Platform: [MacBook Air](Platform/MacBook-Air.md) · [MacBook Pro](Platform/MacBook-Pro.md) · [MacBook Neo](Platform/MacBook-Neo.md) · [iMac](Platform/iMac.md) · [Mac mini](Platform/Mac-mini.md) · [Mac Studio](Platform/Mac-Studio.md) · [Mac Pro](Platform/Mac-Pro.md)

[All features](Features.md) · [How to update](CONTRIBUTING.md)

## Series tracker

| Series | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [M1](Series/M1.md) | 11 | `░░░░░░░░░░` 2% | 10 | 12 | 2 | 501 | 1 |
| [M2](Series/M2.md) | 12 | `░░░░░░░░░░` 5% | 29 | 13 | 1 | 555 | 4 |
| [M3](Series/M3.md) | 12 | `██░░░░░░░░` 16% | 107 | 52 | 20 | 480 | 2 |
| [M4](Series/M4.md) | 12 | `█░░░░░░░░░` 8% | 52 | 8 | 3 | 597 | 2 |
| [M5](Series/M5.md) | 14 | `█░░░░░░░░░` 5% | 47 | 3 | 1 | 818 | 2 |
| [M6](Series/M6.md) | 3 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 170 | 0 |
| [A18 Pro](Series/A18-Pro.md) | 1 | `███░░░░░░░` 35% | 16 | 6 | 0 | 24 | 1 |
| **All** | 65 | `█░░░░░░░░░` 7% | 261 | 94 | 27 | 3145 | 12 |

## Platform tracker

| Platform | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [MacBook Air](Platform/MacBook-Air.md) | 9 | `██░░░░░░░░` 19% | 90 | 30 | 1 | 346 | 4 |
| [MacBook Pro](Platform/MacBook-Pro.md) | 32 | `█░░░░░░░░░` 6% | 109 | 52 | 24 | 1735 | 3 |
| [MacBook Neo](Platform/MacBook-Neo.md) | 1 | `███░░░░░░░` 35% | 16 | 6 | 0 | 24 | 1 |
| [iMac](Platform/iMac.md) | 7 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 336 | 0 |
| [Mac mini](Platform/Mac-mini.md) | 7 | `░░░░░░░░░░` 5% | 16 | 6 | 2 | 301 | 3 |
| [Mac Studio](Platform/Mac-Studio.md) | 8 | `█░░░░░░░░░` 8% | 30 | 0 | 0 | 356 | 1 |
| [Mac Pro](Platform/Mac-Pro.md) | 1 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 47 | 0 |

Progress = working cells / applicable cells. ✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Every change is a commit, so `git log -p status/<board>.yml` shows the history.
