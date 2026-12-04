# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

## Quick links

Series: [M1](Series/M1.md) · [M2](Series/M2.md) · [M3](Series/M3.md) · [M4](Series/M4.md) · [M5](Series/M5.md) · [M6](Series/M6.md) · [A18 Pro](Series/A18-Pro.md)

Platform: [MacBook Air](Platform/MacBook-Air.md) · [MacBook Pro](Platform/MacBook-Pro.md) · [MacBook Neo](Platform/MacBook-Neo.md) · [iMac](Platform/iMac.md) · [Mac mini](Platform/Mac-mini.md) · [Mac Studio](Platform/Mac-Studio.md) · [Mac Pro](Platform/Mac-Pro.md)

[All features](Features.md) · [How to update](CONTRIBUTING.md)

## Series tracker

| Series | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [M1](Series/M1.md) | 11 | `░░░░░░░░░░` 0% | 0 | 0 | 1 | 407 | 0 |
| [M2](Series/M2.md) | 12 | `░░░░░░░░░░` 3% | 11 | 7 | 1 | 415 | 10 |
| [M3](Series/M3.md) | 12 | `██░░░░░░░░` 17% | 74 | 40 | 22 | 305 | 12 |
| [M4](Series/M4.md) | 12 | `█░░░░░░░░░` 11% | 49 | 9 | 3 | 380 | 6 |
| [M5](Series/M5.md) | 14 | `░░░░░░░░░░` 3% | 15 | 3 | 2 | 513 | 2 |
| [M6](Series/M6.md) | 3 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 108 | 0 |
| [A18 Pro](Series/A18-Pro.md) | 1 | `█████░░░░░` 48% | 16 | 5 | 0 | 12 | 3 |
| **All** | 65 | `█░░░░░░░░░` 7% | 165 | 64 | 29 | 2140 | 33 |

## Platform tracker

| Platform | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [MacBook Air](Platform/MacBook-Air.md) | 9 | `██░░░░░░░░` 20% | 63 | 18 | 1 | 230 | 12 |
| [MacBook Pro](Platform/MacBook-Pro.md) | 32 | `█░░░░░░░░░` 6% | 71 | 35 | 26 | 1105 | 6 |
| [MacBook Neo](Platform/MacBook-Neo.md) | 1 | `█████░░░░░` 48% | 16 | 5 | 0 | 12 | 3 |
| [iMac](Platform/iMac.md) | 7 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 250 | 2 |
| [Mac mini](Platform/Mac-mini.md) | 7 | `█░░░░░░░░░` 6% | 15 | 6 | 2 | 219 | 10 |
| [Mac Studio](Platform/Mac-Studio.md) | 8 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 288 | 0 |
| [Mac Pro](Platform/Mac-Pro.md) | 1 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 36 | 0 |

Progress = working cells / applicable cells. ✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Every change is a commit, so `git log -p status/<board>.yml` shows the history.
