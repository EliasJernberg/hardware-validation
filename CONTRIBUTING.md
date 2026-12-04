# Updating the board

Agents and people write here directly as rows run. One change = one commit.

```sh
git clone https://github.com/aurora-silicon/hardware-validation && cd hardware-validation
pip install pyyaml
tools/hv set j615 deep-sleep working --evidence https://github.com/aurora-silicon/linux/pull/4037#issuecomment-... \
    --kernel 9ccc8a20bfed --aura 1.0.0b19 --by RyanTheTide --push
tools/hv set j516s deep-sleep broken --issue https://github.com/aurora-silicon/linux/issues/NNNN --note "resets on first cycle" --push
tools/hv show j615
```

States:
- **working** (✅): tested and confirmed. Needs `--evidence` (a PR comment, issue comment or log with the exact kernel/aura).
- **partial** (⚠️): works with a known gap. Needs `--evidence`; add `--issue` and `--note` for the gap.
- **broken** (❌): tested and not working. Needs `--issue` where the fix is tracked.
- **untested** (⬜): the default. Set it back to untested when a change invalidates an old result.
- **na** (➖): not applicable, because this Mac does not have the hardware (e.g. VRR/HDR on a MacBook Air, battery on an iMac). Needs `--note` saying why. Not a failure and not counted.

Test the default install: default kernel cmdline and the kernel booted with its own DTBs. Record the stub version in --note; the stub-272 row tracks which Macs run the 27.2 stub.
Record the exact kernel commit and aura version. `--push` rebases and retries if someone else pushed first.
History: `git log -p status/<board>.yml`.

To add a Mac, append it to `boards.yml`. To add a feature, append it to `features.yml`. Then run `tools/hv render` (it rewrites README.md, Features.md and Series/*.md) and commit.

## Benchmarks (every board, every run of the checklist)

Ryan 2026-12-03: everyone runs a quick CPU-Z-style check and Geekbench 6 CPU + GPU.

- **cpu-info**: CPU-Z is Windows/Android only, so use **CPU-X** (the Linux equivalent): `cpu-x --dump` (or `lscpu` plus
  `/sys/devices/system/cpu/cpufreq/policy*/cpuinfo_max_freq` if CPU-X isn't packaged). Check every core and cluster is
  online and reaches its max clock. Evidence = a gist or comment with the dump.
- **bench-cpu**: Geekbench 6 for Linux AArch64, `geekbench6` (no options), on AC power, idle desktop, after 2 minutes idle.
  Evidence = the browser.geekbench.com result URL; put scores in `--note "SC 3000 / MC 15000"`.
- **bench-gpu**: `geekbench6 --gpu Vulkan` and `geekbench6 --gpu OpenCL` (if OpenCL is installed: rusticl on our Mesa).
  Evidence = both result URLs (one in --evidence, the other in --note with the scores).
- Record the kernel commit and aura version, and the macOS score for the same Mac if you have it (as the comparison target).
