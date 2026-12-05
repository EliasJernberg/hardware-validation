# J700 (MacBook Neo, T8140) AOP sensors: what the hardware has

Verdict: the Neo's AOP has one sensor service, the ambient light sensor, and it works. It has no accelerometer, gyroscope or lid-angle service. Those are absent hardware, not missing drivers.

## 1. ADT (hardware description, every collected firmware: 26.6.2, 27.2, 27.2.1, 27.3)
Children of `/arm-io/aop/iop-aop-nub` on t8140-j700:
`aop-pio-filters aop-audio aop-voicetrigger aop-scm-xbar aop-gapf-filters smc-control dcp-control als`
No `accel`, no `gyro`. For comparison, the same 27.2 collection lists `accel` + `gyro` on t8142-j704, t6050-k114s, t8132-j713 and t8122-j615.

## 2. AOP firmware announcements (live, stock EDGE kernel)
`drivers/soc/apple/aop_services.rs` registers a platform device for every service the AOP firmware announces from the table
`aop-audio, las, als, accel, gyro, devmotion6, als-temp`, whether or not the DT has a child for it
(this is how K114s showed `accel.2.auto`/`gyro.3.auto` with no driver before linux#4441 added the DT nodes).
On the Neo the firmware announces only `als` and `aop-audio`: no `las.*`, `accel.*`, `gyro.*` or `devmotion6.*` device exists.
The lid is reported by the SMC (`Apple SMC power/lid events` input device, has_lid_open_sensor in smc-pmu), and it works: see `mic-lid-disconnect` and `touchid-lid-disable`.

## 3. Live snapshot
```
# 2026-12-06T09:35:17+11:00 7.3.0-f5f6446c0265-47515862135.1-aurora-edge
## AOP service devices (platform, *.auto under the AOP)
alarmtimer.0.auto driver=alarmtimer compatible=none
als.1.auto driver=iio_aop_als compatible=apple,t8140-aop-als apple,aop-als 
audio.2.auto driver=snd_soc_apple_aop compatible=apple,t8140-aop-audio 
xhci-hcd.3.auto driver=xhci-hcd compatible=none
## live DT children of /soc/aop@310c00000
als
audio
## IIO
iio:device0 aop-sensors-als illuminance=619.317138
## input lid switch
Apple SMC power/lid events
```
Captured read-only over ssh, no reboot, no module changes. Tainted: no (ADT facts and our own Linux reads).
