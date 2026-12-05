# Mesa #1774 host acceleration structures on J700

The saved Fedora 44 ICD and the exact Mesa `f1f850e0598a7984341c1957c5d3ace44833cabb` Borealis overlay both exposed `accelerationStructureHostCommands` and passed all six host acceleration-structure Vulkan CTS cases. They covered triangle and AABB builds grouped by primitive, geometry and instance. The candidate ICD SHA-256 was `f93855b8df3c0aca4a339449d0ddcc686e88eb5e0125e02b50304b8dc502164a`. The tester reported zero GPU faults or driver warnings and verified the saved `acabd4d3` boot, default ICD and recovery routes after cleanup.

[Paired native report](https://github.com/aurora-silicon/mesa/pull/1774#issuecomment-7447570072) · [Exact overlay build](https://github.com/aurora-silicon/cloud-build/actions/runs/47581021369)
