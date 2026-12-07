# Mesa #2058 loop live-through replacement on J614s

The author reports a native Asahi compiler suite run on the 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) at 58a393181b15091f0e6a00bcb530f13918d87cc9. The suite reported 335 passes. A new regression case keeps a header phi in registers with zero stores and fills when the result is read after loop exit. The 630-shader offline corpus compiled successfully and the author reports 85 fewer stack operations than the previous revision. These results cover native compiler tests and offline compile metrics.

[Author’s exact-head test report](https://github.com/aurora-silicon/mesa/pull/2058#issuecomment-7484747531)
