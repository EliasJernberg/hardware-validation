# Aurora hardware validation board

Live status of every feature on every Mac, written by the team's agents and people as rows run.

## Quick links

[M1](Series/M1.md) · [M2](Series/M2.md) · [M3](Series/M3.md) · [M4](Series/M4.md) · [M5](Series/M5.md) · [M6](Series/M6.md) · [A18 Pro](Series/A18-Pro.md) · [All features](Features.md) · [How to update](CONTRIBUTING.md)

## Series tracker

| Series | Macs | Progress | ✅ | ⚠️ | ❌ | ⬜ | ➖ |
|---|---|---|---|---|---|---|---|
| [M1](Series/M1.md) | 11 | `░░░░░░░░░░` 0% | 0 | 0 | 1 | 428 | 0 |
| [M2](Series/M2.md) | 12 | `░░░░░░░░░░` 0% | 0 | 1 | 1 | 466 | 0 |
| [M3](Series/M3.md) | 12 | `██░░░░░░░░` 16% | 74 | 40 | 22 | 314 | 18 |
| [M4](Series/M4.md) | 12 | `█░░░░░░░░░` 11% | 49 | 9 | 3 | 398 | 9 |
| [M5](Series/M5.md) | 14 | `░░░░░░░░░░` 3% | 15 | 3 | 2 | 528 | 2 |
| [M6](Series/M6.md) | 3 | `░░░░░░░░░░` 0% | 0 | 0 | 0 | 117 | 0 |
| [A18 Pro](Series/A18-Pro.md) | 1 | `████░░░░░░` 44% | 16 | 5 | 0 | 15 | 3 |
| **All** | 65 | `█░░░░░░░░░` 6% | 154 | 58 | 29 | 2266 | 32 |

Progress = working cells / applicable cells. ✅ working · ⚠️ partial · ❌ not working (links to its issue) · ⬜ untested · ➖ not applicable (this Mac lacks the hardware). Click a mark for the receipt.

Update with `tools/hv set <board> <feature> <state> --evidence URL` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Every change is a commit, so `git log -p status/<board>.yml` shows the history.
