# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

## Quick links

Series: [M1](Series/M1.md) · [M2](Series/M2.md) · [M3](Series/M3.md) · [M4](Series/M4.md) · [M5](Series/M5.md) · [M6](Series/M6.md) · [A18 Pro](Series/A18-Pro.md)

Platform: [MacBook Air](Platform/MacBook-Air.md) · [MacBook Pro](Platform/MacBook-Pro.md) · [MacBook Neo](Platform/MacBook-Neo.md) · [iMac](Platform/iMac.md) · [Mac mini](Platform/Mac-mini.md) · [Mac Studio](Platform/Mac-Studio.md) · [Mac Pro](Platform/Mac-Pro.md)

[All features](Features.md) · [How to update](CONTRIBUTING.md)

## Series tracker

| Series | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [M1](Series/M1.md) | 11 | `░░░░░░░░░░` 0% | 0 | 0 | 1 | 428 | 0 |
| [M2](Series/M2.md) | 12 | `░░░░░░░░░░` 2% | 11 | 7 | 1 | 449 | 0 |
| [M3](Series/M3.md) | 12 | `██░░░░░░░░` 16% | 74 | 40 | 22 | 314 | 18 |
| [M4](Series/M4.md) | 12 | `█░░░░░░░░░` 11% | 49 | 9 | 3 | 398 | 9 |
| [M5](Series/M5.md) | 14 | `░░░░░░░░░░` 3% | 15 | 3 | 2 | 528 | 2 |
| [M6](Series/M6.md) | 3 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 117 | 0 |
| [A18 Pro](Series/A18-Pro.md) | 1 | `████░░░░░░` 44% | 16 | 5 | 0 | 15 | 3 |
| **All** | 65 | `█░░░░░░░░░` 7% | 165 | 64 | 29 | 2249 | 32 |

## Platform tracker

| Platform | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [MacBook Air](Platform/MacBook-Air.md) | 9 | `██░░░░░░░░` 19% | 63 | 18 | 1 | 248 | 21 |
| [MacBook Pro](Platform/MacBook-Pro.md) | 32 | `█░░░░░░░░░` 6% | 71 | 35 | 26 | 1114 | 6 |
| [MacBook Neo](Platform/MacBook-Neo.md) | 1 | `████░░░░░░` 44% | 16 | 5 | 0 | 15 | 3 |
| [iMac](Platform/iMac.md) | 7 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 271 | 2 |
| [Mac mini](Platform/Mac-mini.md) | 7 | `█░░░░░░░░░` 5% | 15 | 6 | 2 | 250 | 0 |
| [Mac Studio](Platform/Mac-Studio.md) | 8 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 312 | 0 |
| [Mac Pro](Platform/Mac-Pro.md) | 1 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 39 | 0 |

Progress = working cells / applicable cells. ✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Every change is a commit, so `git log -p status/<board>.yml` shows the history.
