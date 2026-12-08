# Aurora Diag #42 J616s launcher check

ISSUE-BURNDOWN tested the launcher from exact `7c9793d356b4eec3fd35176efc047327732652aa` on the saved J616s Fedora Edge boot. REVIEW8 matched the test log's launcher SHA-256 `285f962eb3edb0abba927cc8b9651ec4ee1625c1a22f38fd8560c2f997aa87f6` to the PR file. The pinned archive reached `dj-check --help`. The wrong-digest control exited with status 1. The saved boot, kernel, SELinux enforcing state and zero failed units matched after the test. There was no playback or reboot. [Exact PR test report](https://github.com/aurora-silicon/aurora-diag/pull/42)
