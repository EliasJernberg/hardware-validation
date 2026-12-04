# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

## Quick links

Series: [M1](Series/M1.md) · [M2](Series/M2.md) · [M3](Series/M3.md) · [M4](Series/M4.md) · [M5](Series/M5.md) · [M6](Series/M6.md) · [A18 Pro](Series/A18-Pro.md)

Platform: [MacBook Air](Platform/MacBook-Air.md) · [MacBook Pro](Platform/MacBook-Pro.md) · [MacBook Neo](Platform/MacBook-Neo.md) · [iMac](Platform/iMac.md) · [Mac mini](Platform/Mac-mini.md) · [Mac Studio](Platform/Mac-Studio.md) · [Mac Pro](Platform/Mac-Pro.md)

[All features](Features.md) · [How to update](CONTRIBUTING.md)

## Series tracker

| Series | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [M1](Series/M1.md) | 11 | `░░░░░░░░░░` 2% | 10 | 12 | 2 | 393 | 2 |
| [M2](Series/M2.md) | 12 | `█░░░░░░░░░` 6% | 28 | 14 | 1 | 398 | 15 |
| [M3](Series/M3.md) | 12 | `██░░░░░░░░` 17% | 75 | 40 | 22 | 316 | 12 |
| [M4](Series/M4.md) | 12 | `█░░░░░░░░░` 11% | 50 | 10 | 3 | 390 | 6 |
| [M5](Series/M5.md) | 14 | `░░░░░░░░░░` 3% | 16 | 3 | 2 | 526 | 2 |
| [M6](Series/M6.md) | 3 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 111 | 0 |
| [A18 Pro](Series/A18-Pro.md) | 1 | `█████░░░░░` 47% | 16 | 6 | 0 | 12 | 3 |
| **All** | 65 | `█░░░░░░░░░` 8% | 195 | 85 | 30 | 2146 | 40 |

## Platform tracker

| Platform | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [MacBook Air](Platform/MacBook-Air.md) | 9 | `███░░░░░░░` 26% | 81 | 25 | 1 | 210 | 16 |
| [MacBook Pro](Platform/MacBook-Pro.md) | 32 | `█░░░░░░░░░` 6% | 82 | 48 | 27 | 1110 | 8 |
| [MacBook Neo](Platform/MacBook-Neo.md) | 1 | `█████░░░░░` 47% | 16 | 6 | 0 | 12 | 3 |
| [iMac](Platform/iMac.md) | 7 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 257 | 2 |
| [Mac mini](Platform/Mac-mini.md) | 7 | `█░░░░░░░░░` 6% | 16 | 6 | 2 | 224 | 11 |
| [Mac Studio](Platform/Mac-Studio.md) | 8 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 296 | 0 |
| [Mac Pro](Platform/Mac-Pro.md) | 1 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 37 | 0 |

Progress = working cells / applicable cells. ✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Every change is a commit, so `git log -p status/<board>.yml` shows the history.
