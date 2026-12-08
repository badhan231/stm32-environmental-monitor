# Contributing

1. Create an STM32CubeIDE project for STM32F103C8Tx.
2. Keep generated HAL/CMSIS files and application code clearly separated.
3. Document board revisions, clock assumptions, linker memory reservations, and
   any external wiring.
4. Test timer accuracy, RTC recovery, flash endurance/recovery, and UART behavior.
5. Do not commit generated build output (`Debug/`, `Release/`, `.elf`, `.hex`, `.bin`).

Please include compiler and STM32CubeIDE/CubeMX versions in bug reports.
