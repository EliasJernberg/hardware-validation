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

Test the default install: default kernel cmdline, the 27.2 stub, and the kernel booted with its own DTBs.
Record the exact kernel commit and aura version. `--push` rebases and retries if someone else pushed first.
History: `git log -p status/<board>.yml`.

To add a Mac, append it to `boards.yml`. To add a feature, append it to `features.yml`. Then run `tools/hv render` and commit.
