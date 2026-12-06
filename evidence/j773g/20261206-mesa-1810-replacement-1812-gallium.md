# Mesa #1810 replacement and #1812 Gallium validation on J773g

Separate loader-confirmed arm64 Gallium overlays ran on stock kernel `7.3.0-j773g-w4248`, boot `79ce4f29-d60a-4af0-ad32-9debde939fb7`. Neither produced GPU errors, and stock drivers remained intact after cleanup.

- #1810 at `a5c9cc79e3d00517bf3b8ffde10bd3fe7690ad81`: cold run wrote ten cache files, warm hit passed, and a truncated cache index was rejected and rebuilt with no GL error. Queries and transform feedback passed. [Exact result](https://github.com/aurora-silicon/mesa/pull/1810#issuecomment-7450225320)
- #1812 at `f4e38e28a281da1eece46ac4e7f63c78fc15786a`: inverted conditional rendering skipped the draw at 4,096 samples on the candidate, while stock drew it. Both regular and inverted conditions passed for zero and positive sample counts. Flushed query waits and query-buffer-object smoke passed. [Exact result](https://github.com/aurora-silicon/mesa/pull/1812#issuecomment-7450225860)
