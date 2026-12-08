# STM32CubeMX configuration

Target: **STM32F103C8Tx / Blue Pill**

Configure the following peripherals in STM32CubeMX, then generate an STM32CubeIDE
project and copy the application implementation into the generated project.

| Peripheral | Required setup |
|---|---|
| SYS | Serial Wire debug |
| RCC | HSE crystal if fitted; configure the system clock to 72 MHz only after verifying the board clock hardware |
| ADC1 | Enable internal temperature sensor (`TSVREFE`); channel 16; 12-bit; long sampling time (239.5 cycles) |
| TIM3 | Update interrupt at 1 Hz only if using a software 60-tick sampler; alternatively configure a true 60-second period |
| USART2 | Asynchronous, 115200 baud, 8 data bits, no parity, 1 stop bit |
| GPIO | PA5, PA6, PA7 outputs for the three status LEDs (verify board wiring) |
| RTC | Configure the RTC clock source and backup-domain handling; set the calendar in application code |

## Important timer correction

The values `Prescaler = 7200-1` and `Period = 60000-1` do **not** produce a 60-second
period from a 72 MHz timer clock. Timer clocking also depends on the APB1 prescaler.
Calculate and verify the actual TIM3 input clock and update frequency. A safer design
is a 1 Hz timer tick plus a 60-tick software counter.

## Wiring

- USB-UART adapter TX -> PA3 (USART2 RX)
- USB-UART adapter RX -> PA2 (USART2 TX)
- USB-UART GND -> Blue Pill GND
- Use 3.3 V logic levels. Do not connect a 5 V UART signal directly to the MCU.
- LEDs require current-limiting resistors; confirm polarity and pin assignments.
