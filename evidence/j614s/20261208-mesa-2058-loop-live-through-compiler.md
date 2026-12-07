# Mesa #2058 loop live-through compiler validation on J614s

The author reports an Asahi compiler suite run on the 14-inch MacBook Pro M4 Pro (J614s, G17P / AGX3B) at 427805dabb5ecddbe8f1fd8a31727b22d54d14ca. With assertions enabled, the suite reported 335 passes, three skips and zero failures. The added case checks that a value spilled before a loop and read only after it fills on exit.

The offline G17P corpus compiled 630/630 shaders. On top of #2054 and #2056, the report records 12,225 fewer instructions, 6,056 fewer stack operations, 788 fewer bytes of scratch and 284 improved shaders. With #2057 also stacked, the report records 13,657 fewer instructions and 5,745 fewer stack operations. These results cover the author’s compiler tests and offline corpus. Physical GPU execution and runtime performance were outside this run.

[Author’s exact-head test report](https://github.com/aurora-silicon/mesa/pull/2058)
