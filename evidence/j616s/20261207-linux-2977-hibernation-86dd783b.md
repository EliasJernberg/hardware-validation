# Linux #2977 hibernation on J616s

- Revision: kernel and J616s DTB built from `86dd783b6573`, with Stage 2 from merged Aura #653. The current PR head at readback is `87ff6078`.
- Target: J616s, M4 Pro, T6040.
- Result: The reporter completed a power-off hibernation and restore cycle in 42.35 s with return code zero and no kernel oops or BUG. The watchdog backstop armed and disarmed. GPU firmware restarted and OpenGL completed both 300-frame checks. Embedded and both external display links were restored. The reporter also recorded Wi-Fi, Ethernet and Bluetooth recovery.
- Scope: Historical exact kernel and DTB result for the reported revision. AOP remained offline after the loading boot exercised the unsupported ordering, and the report noted a PMP acknowledgment warning and transient errors during other device reprobes.
- Source: https://github.com/aurora-silicon/linux/pull/2977#issuecomment-7443250634
