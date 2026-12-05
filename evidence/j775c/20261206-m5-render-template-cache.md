# J775c M5 render template cache

The Linux #4548 author reports the J775c Mac Studio M5 Max (G17C B1) booted
candidate `7.3.0-1-1.45401-ARCH` at exact Linux head
`7f091066c20e839df1458e0500ace221e65ebb67` with Borealis Mesa `e1a6eb6a266c`.
The author bracketed the candidate with two baseline boots at `f0b84cbd3127`.

- Vulkan smoke passed 20 of 20 checks and GPU stress passed 17 of 17.
- The four `render.postfx` runs hit the template cache at over 99.99 percent.
- Template counters reported zero mismatches and zero unmapped submissions.
  Stress reported zero kernel errors, GPU faults, or failed units.
- The machine rebooted unaided after stress. The reported run covers M5 G17.

[Author run and bracketed workload results](https://github.com/aurora-silicon/linux/pull/4548)
