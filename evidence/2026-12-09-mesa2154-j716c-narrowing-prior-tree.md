# Mesa #2154 J716c narrowing conversion comparison

The J716c M5 Max Vulkan CTS A/B used candidate `b34bc2284513` on kernel `7.3.0-daily8+`. The PR records that it carries the same two-commit change before a later rebase. Both arms passed all 83,633 supported cases out of 91,732 attempted, with identical outcomes, zero failures or crashes, and zero GPU errors in the log. Tainted evidence: no. [J716c comparison and build scope](https://github.com/aurora-silicon/mesa/pull/2154)

The later host compiler result used the same source tree as PR head `4b65e08fc1c4bfdb1557b194a685fccded61bdd5`, with 2,373 compiler tests reported passing and one skipped. The physical CTS result is recorded against its earlier candidate SHA.
