# Linux #4907 external DCP relinking on J616c

- Target: J616c, T6041, with DCP firmware reported as 27.2.1 / 26B131.
- Revision scope: PR head at intake `9e01720bd279279f8c642eb1964439dadba1c89d`. The author reports testing the patch but gives no separate installed kernel SHA.
- Result: Across two consecutive deep sleep cycles, the reporter observed all five DCP instances warm restart. A Type-C DP display left attached regained 3840x2160 at 60 Hz with 10-bit output in about one second. On the second run, a display connected after wake trained and lit immediately. The reporter saw zero S2R, DART or PHY errors.
- Scope: T6041 Type-C DP, including attached and post-wake plug scenarios. T6040 and a fixed HDMI sink kept active across sleep remain outside this trial.
- Source: https://github.com/aurora-silicon/linux/pull/4907
