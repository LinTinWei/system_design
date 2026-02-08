### Power up
1. After Power on, MCU enter into reset vector(or FPGA into INIT)
2. EN_REG = 0, RST_N = 0
3. set GPIO/UART (only do the fundamental)
4. EN_REG = 1
5. Wait PGOOD = 1, (<100ms) or timeout fail
6. delay 5ms (T_STABLE)
7. RST_N = 1 release sensor/reset domain
8. delay 10ms (T_SENSOR_BOOT)
9. I2C initialize sensor (write config)
10. Start read temperature and log periodly.

### parameters:
- T_PGOOD_TIMEOUT = 10 ms (等 PGOOD 最久)
- T_STABLW = 5 ms (PGOOD 後再穩定一下)
- T_SENSOR_BOOT = 10 ms (sensor reset release 後等內部啟動)
- T_RETRY_BACKOFF = 500 ms (重試前冷卻)
