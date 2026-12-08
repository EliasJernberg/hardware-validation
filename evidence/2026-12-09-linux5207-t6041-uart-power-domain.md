# Linux #5207 T6041 UART power-domain verification

The PR author reports a native J616c pass using the DTB compiled from exact head `b3b6d68e864cfe7860d5997d88c77c0aeaf942b6`. GX-ROWS separately compiled and checked the same source on J316s, J473, J713 and J616s. Each host passed all seven T6040/T6041 DTB checks, produced byte-identical DTBs, and rejected both deliberate power-domain mutations. Those four runs exercised the build and check tooling in userspace.

Independent landing readback verified the GitHub-signed two-parent merge at `2bd7c49510da756ff84d9ba8236db345bb93ca91`. All five changed blobs match the reviewed head. [J616c result](https://github.com/aurora-silicon/linux/pull/5207) · [Four-family DT compilation](https://github.com/aurora-silicon/linux/pull/5207#issuecomment-7531667253)
