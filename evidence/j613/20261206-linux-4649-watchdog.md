# Linux #4649 watchdog on J613

On exact `e90ae1153d75cbc152088493caf9ec175112ac31`, J613 rejected zero watchdog timeouts before and after sleep. Changing the timeout, keeping the timer alive and restoring PID 1 ownership worked. One s2idle and one deep cycle completed with the watchdog armed and no spurious reset or watchdog warnings.

[Exact result](https://github.com/aurora-silicon/linux/pull/4649#issuecomment-7450260731)
