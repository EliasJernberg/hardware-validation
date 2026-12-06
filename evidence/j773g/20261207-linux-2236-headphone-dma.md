# J773g headphone enumeration and silent DMA

The [J773g report](https://github.com/aurora-silicon/linux/pull/2236#issuecomment-7461055806)
covers Linux #2236 head e89ad368f4cf534e24477a25433169c2543d5606
in trial 7.3.0-j773g-pass7+ on main 8e1117eb5f06. The codec,
AOP and both ADMAC controllers probed. ALSA enumerated the jack
for playback and capture, and mixer and jack controls appeared.
Unplugged silent playback and capture-to-null completed without
errors or xruns. Physical CTIA jack detection, analog playback
and analog capture were outside the trial.
