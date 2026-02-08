# Signal List - IC-based Temperature Sensing System

## Power
- VIN_12V		: Main input supply (12V)
- VREG_3V3		: Regulated rail for MCU/FPGA + Sensor (3.3V)
- GND			: Ground

## Regulator Control & Status
- EN_REG           : Regulator enable (MCU/FPGA -> Regulator)
- PGOOD            : Power-good indicator (Regulator -> MCU/FPGA)
- FAULT_REG        : Regulator fault (UVLO/OCP/OTP) (Regulator -> MCU/FPGA) [optional]

## Reset / System Control
- RST_N            : System reset active-low (MCU/FPGA -> Sensor/Subsystem)
- WDOG_KICK        : Watchdog service (MCU internal or external) [optional]

## Temperature Sensor Interface (choose one)
### Option A: I2C
- I2C_SCL          : I2C clock
- I2C_SDA          : I2C data
- TEMP_INT_N       : Temperature alert/interrupt (Sensor -> MCU) [optional]

### Option B: SPI (if sensor uses SPI)
- SPI_SCK
- SPI_MOSI
- SPI_MISO
- SPI_CS_N

## Host / Logging
- UART_TX          : MCU -> Host PC
- UART_RX          : Host PC -> MCU (commands) [optional]

## Debug (optional but recommended)
- TESTPOINT_VREG   : VREG_3V3 probe
- TESTPOINT_PGOOD  : PGOOD probe
- GPIO_DBG0..n     : State indicator pins
