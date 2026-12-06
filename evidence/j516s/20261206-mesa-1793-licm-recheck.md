# Mesa #1793 LICM recheck on J516s

J516s ran the exact Mesa `e7115a9a865eae0570f22e314d3548f09a8a0dcf` Borealis overlay on stock kernel `7.3.0-f3822`. Native compiler controls passed 14/14, including unreachable preheaders and unreachable loop-body dominance. The runner verified loaded stock and candidate libraries, removed the overlay, and verified the restored stock library and unchanged boot.

[Exact hardware result](https://github.com/aurora-silicon/mesa/pull/1793#issuecomment-7448524950)
