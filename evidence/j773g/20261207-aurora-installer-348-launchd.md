# Aurora Installer #348 launchd teardown checks on Mac mini M4

- Revision: `7d818f380220c8dbbf1ceb73bb385fa5394840ab`.
- Target: Mac16,10 (J773g), macOS 27.3 build 26C5035r.
- Result: system Bash 3.2 parsed the postinstall script and expanded the range through 250. All seven mock teardown/bootstrap cases passed, along with the daemon-plist, must-close and postinstall shell suites. The real launchctl query for an absent system label exited immediately with status 113.
- Scope: exact-head native shell fixtures and read-only launchctl query. This did not replace an active daemon during a root package upgrade.
- Source: https://github.com/aurora-silicon/aurora-installer/pull/348#issuecomment-7462614501
