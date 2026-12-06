# J313 Mesa robust-index control

The [Mesa #1948 author](https://github.com/aurora-silicon/mesa/pull/1948)
reports testing head addc2bceb096e16674542b61d6f109c7bf3921af against
base eae5e1a3ca5 on J313 M1. Both arms passed all 360 selected
Vulkan indirect draw cases with no new GPU errors or failed units.
J313 exercises the existing dispatch path.
