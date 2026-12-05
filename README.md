# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

## Quick links

Series: [M1](Series/M1.md) · [M2](Series/M2.md) · [M3](Series/M3.md) · [M4](Series/M4.md) · [M5](Series/M5.md) · [M6](Series/M6.md) · [A18 Pro](Series/A18-Pro.md)

Platform: [MacBook Air](Platform/MacBook-Air.md) · [MacBook Pro](Platform/MacBook-Pro.md) · [MacBook Neo](Platform/MacBook-Neo.md) · [iMac](Platform/iMac.md) · [Mac mini](Platform/Mac-mini.md) · [Mac Studio](Platform/Mac-Studio.md) · [Mac Pro](Platform/Mac-Pro.md)

[All features](Features.md) · [How to update](CONTRIBUTING.md)

## Series tracker

| Series | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [M1](Series/M1.md) | 11 | `░░░░░░░░░░` 5% | 25 | 8 | 3 | 498 | 1 |
| [M2](Series/M2.md) | 12 | `█░░░░░░░░░` 8% | 50 | 12 | 3 | 542 | 4 |
| [M3](Series/M3.md) | 12 | `██░░░░░░░░` 17% | 117 | 50 | 22 | 480 | 2 |
| [M4](Series/M4.md) | 12 | `█░░░░░░░░░` 11% | 77 | 10 | 6 | 577 | 2 |
| [M5](Series/M5.md) | 14 | `█░░░░░░░░░` 8% | 67 | 6 | 4 | 804 | 2 |
| [M6](Series/M6.md) | 3 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 173 | 0 |
| [A18 Pro](Series/A18-Pro.md) | 1 | `██████░░░░` 62% | 28 | 6 | 0 | 11 | 1 |
| **All** | 65 | `█░░░░░░░░░` 10% | 364 | 92 | 38 | 3085 | 12 |

## Platform tracker

| Platform | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [MacBook Air](Platform/MacBook-Air.md) | 9 | `███░░░░░░░` 26% | 120 | 32 | 8 | 307 | 4 |
| [MacBook Pro](Platform/MacBook-Pro.md) | 32 | `█░░░░░░░░░` 8% | 156 | 48 | 27 | 1719 | 3 |
| [MacBook Neo](Platform/MacBook-Neo.md) | 1 | `██████░░░░` 62% | 28 | 6 | 0 | 11 | 1 |
| [iMac](Platform/iMac.md) | 7 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 343 | 0 |
| [Mac mini](Platform/Mac-mini.md) | 7 | `█░░░░░░░░░` 8% | 28 | 5 | 3 | 296 | 3 |
| [Mac Studio](Platform/Mac-Studio.md) | 8 | `█░░░░░░░░░` 8% | 32 | 1 | 0 | 361 | 1 |
| [Mac Pro](Platform/Mac-Pro.md) | 1 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 48 | 0 |

Progress = working cells / applicable cells. ✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Every change is a commit, so `git log -p status/<board>.yml` shows the history.
