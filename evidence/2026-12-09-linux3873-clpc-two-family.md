# Linux #3873 shared CLPC and GPU regression

J700 and J616s booted the single-PR cloud build `48057677660` from exact
`0bfc767976f344e9ec788bd5172f82836b673f71` with matched DTBs and SELinux
enforcing. Both machines bound the CLPC controller, exposed an Aurora
GPU render node and enabled the internal display. J700 exposed PMP
hwmon. J616s reported the ANE CLPC input attached.

Both runs reported zero CLPC/Asahi errors and no oops or warnings. Both
restored the saved kernel with zero failed units. These rows exercise
the shared CLPC and GPU paths on T8140 and T6040. The T8142-specific
changes for J813/J815 still lack a direct result in this receipt.

[Two-family exact hardware verification](https://github.com/aurora-silicon/linux/pull/3873#issuecomment-7518856392)
