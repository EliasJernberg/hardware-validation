# J773g RTKit OSLog and s2idle

The [J773g report](https://github.com/aurora-silicon/linux/pull/3384#issuecomment-7362269638)
covers Linux #3384 revision 4971a29aa4cb58db201c11df1a49679b9cd2cd6e
on kernel 7.3.0-j773g-comp6a with firmware 27.2.
Two guarded s2idle cycles and a third with active NCM gadget resumed
cleanly. No RTKit errors, crashes or warnings were reported.
Post-sleep idle system power was 5.34 W. The tested display setup
exposed no soundcards. The run used the earlier PR revision.
