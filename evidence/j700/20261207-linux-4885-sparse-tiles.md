# J700 G17 sparse tile advertisement

The [Linux #4885 author](https://github.com/aurora-silicon/linux/pull/4885)
reports testing the exact driver hunk from PR head
02f5fa57e6b49d546dfbc14bbd2670cc3c52a8be in the J700 Pass 11
combined kernel. The DRM parameters advertised sparse tiles.
Sparse CTS reported 21 passes and 49 unsupported cases, with zero
failures. The wider regression selection reported 119 passes and
25 unsupported cases, with zero failures. The report records clean
s2idle and no subsystem warnings or GPU faults.
