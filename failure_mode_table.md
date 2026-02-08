# Failure Mode Table — Temperature Sensor System

| ID | Failure Mode | Likely Cause | Symptom | Detection | Mitigation / Design Action |
|---:|---|---|---|---|---|
| F01 | PGOOD never asserts | overload, wrong soft-start, regulator issue | system never boots | timeout on PGOOD | retry sequence; disable EN_REG; raise error code |
| F02 | VREG overshoot at startup | poor compensation, too-light load, wrong RC | sensor latch-up / wrong reading | scope/ADC check VREG | add RC soft-start, preload resistor, verify via SPICE transient |
| F03 | Reset released too early | fixed delay too short, PGOOD glitch | I2C init fails / sensor stuck | init NACK / bus stuck | gate reset release on PGOOD stable + extra delay |
| F04 | Brown-out during operation | input droop, load step, cable/connector | random resets / data corruption | BOR flag, PGOOD drop, VREG ADC | enter safe state; log event; optional hold reset until stable |
| F05 | I2C NACK / bus stuck low | noise, sensor not ready, SDA held | cannot read temp | I2C driver error | bus recovery (toggle SCL), retry, re-init sensor |
| F06 | TEMP_INT false triggers | EMI/noise, long trace, weak pull-up | spurious alarms | debounce counter | digital debounce; stronger pull-up; RC filter |
| F07 | Temperature reading jump | ADC noise, digital filter missing, sensor fault | unstable value | range check / slope check | moving average / median; outlier rejection; fallback mode |
| F08 | Over-temp not caught | thresholds wrong, INT not wired | no protection | periodic polling | implement both INT + polling; assert safe shutdown on high temp |
| F09 | UART log lost / overflow | too much print, baud mismatch | missing records | host parse errors | binary frame + ring buffer; rate limit logs |
| F10 | Watchdog reset loop | stuck state machine | repeated reboot | reset reason register | add “safe-mode”; store last error; backoff retries |
