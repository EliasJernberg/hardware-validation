# Mesa #2201 J714s acceleration-structure dispatch overlap

- Exact PR head `c91d73b72385375c15f6afa02e059e04f01ef542`. J714s (G17S B1) used `7.3.0-m5-fast`. [Test receipt](https://github.com/aurora-silicon/mesa/pull/2201#issuecomment-7537886188)
- In each of three runs, 21,140 of 33,098 non-geometry-shader ray-query acceleration-structure cases and 6,734 of 10,279 ray-tracing pipeline acceleration-structure cases passed. The remaining cases were skipped and none failed. The ray-query miscellaneous subset passed 52/52 each run and API smoke passed 8/8. The author reported zero GPU faults or new kernel errors.
- This result is scoped to the G17S path. The exact candidate has an open review on the scope of its acceleration-structure eligibility check. [Review](https://github.com/aurora-silicon/mesa/pull/2201#pullrequestreview-6253078474)
