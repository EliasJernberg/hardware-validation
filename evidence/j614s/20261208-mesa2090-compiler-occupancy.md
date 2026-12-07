# J614s Mesa #2090 native compiler occupancy checks

The contributor tested `5975670d6916e966e661a3ade59d017843cd5384` on J614s (M4 Pro, G17P, AGX3B). The texture compute fixture used 178 register halves before the change and reached at most 160 with zero scratch afterward. The assertions-enabled Asahi suite reported 337 passes, three skips and zero failures. [Contributor results](https://github.com/aurora-silicon/mesa/pull/2090)

In the 630-shader compiler corpus, one shader moved from the 184-half to the 160-half tier with 289 fewer instructions and zero spills or scratch. The author reported zero corpus regressions. This receipt covers compiler results on arm64. GPU execution and measured application throughput remain unreported.
