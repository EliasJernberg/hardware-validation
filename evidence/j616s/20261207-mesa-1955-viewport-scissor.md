# J616s native AGX3 viewport and scissor fast paths

The [Mesa #1955 author](https://github.com/aurora-silicon/mesa/pull/1955)
reports 268 passing Asahi tests and live Vulkan readback on J616s
M4 Pro. The PR head at readback was
471a6515bae626a50a5ef8f5b57f797d5c02da35. Live controls covered
viewport tiles, scissor-only and viewport-only updates, VDM chunk
rollover, and fallback on height, depth range and scissor transitions.
The author reports CPU recording time per viewport draw falling from
303.6 to a minimum of 63.8 ns, while the plain control stayed at 7.8 ns.

The [replacement report](https://github.com/aurora-silicon/mesa/pull/1955#issuecomment-7461958615)
identifies head ad7173599b60a335fd11d8746a347561c310ebdf after
the update onto aurora-wip. The Asahi suite passed 268/268 and
the CPU upload benchmark passed. All seven live Vulkan pixel
readback controls passed, including rollover and fallback cases.
