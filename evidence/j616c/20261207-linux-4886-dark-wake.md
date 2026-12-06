# J616c dark-wake trial

The [Linux #4886 author](https://github.com/aurora-silicon/linux/pull/4886)
reports testing a J616c M4 Max with kernel 7.3.0-j616c-nixos.
The PR head at readback was 2da6966bd3612ec580c27303b7d50e507ae45a6e.
Lid-close/open suspend and resume passed. Closed-lid MagSafe unplug
and replug produced two dark wakes, with radio firmware initialization
deferred and display outputs kept off. Opening the lid restored display,
Wi-Fi and Bluetooth. Rapid lid cycling reported no hangs. The report
does not give a separate source identity for the booted trial kernel.
