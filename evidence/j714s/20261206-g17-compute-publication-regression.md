# J714s earlier G17 compute publication regression

A maintainer tested a J714s M5 Pro with the same kernel and two Aurora GPU
modules. The baseline module from main `35ddf947` passed compute and render
checks, 29,478 multi-queue Vulkan CTS cases, deep sleep and render after wake.
The combined candidate module carried Linux #3704, #3976 and #3956. Its first
two desktop GPU clients lost their devices during boot with `ENODEV`.

The report traces the result to the shared compute aperture. The candidate
selected that path for the M5 graph, which lacked its required boot-control
object. The module build IDs were `605e8de9` for the baseline and `f3ddf9e2`
for the combined candidate. This result is from the earlier combined test.
Review of #3704 at `176d2fec9e78b5c4a236fa475aa3910f03508353` found the same
control flow. A current-head native rerun remains open.

[Maintainer's matched J714s driver comparison](https://github.com/aurora-silicon/linux/pull/3704#issuecomment-7402707566)
