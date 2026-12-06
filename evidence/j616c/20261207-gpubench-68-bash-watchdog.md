# gpubench #68 watchdog compatibility on J616c

- Revision: `209aa46f0ba7eafd93399ad24c29535b75bb45a1`.
- Target: J616c M4 Max, macOS 27.2.1 (26B131), system Bash 3.2.57.
- Result: The author reports all tools shell scripts parsed, both watchdog controls passed, and the Metal core-a smoke recorded 23 successful rows. The runner-plan suite reported 37 passes and four pre-existing Linux-runner failures on macOS attributed to BSD sed.
- Scope: macOS Bash parsing, watchdog behavior and Metal smoke as reported on the pull request.
- Source: https://github.com/aurora-silicon/gpubench/pull/68
