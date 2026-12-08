# Implementation status and required fixes

This repository is packaged for publishing and further development. The supplied
write-up is a project specification with code excerpts; it is **not yet a complete,
verified, buildable firmware project**. The STM32Cube HAL, startup files, linker
script, generated initialization code, and several application helpers were not
included in the supplied material.

Before compiling or flashing, address these issues:

1. **Flash programming API:** STM32F1 flash programming is not the STM32L4-style
   64-bit `FLASH_TYPEPROGRAM_DOUBLEWORD` operation. Use the programming granularity
   supported by the exact STM32F103 HAL/device (normally half-word programming),
   with aligned addresses and page-aware erase logic.
2. **Flash capacity and reserved pages:** `0x0800F000` may overlap application code
   or exceed the intended reserved area depending on the exact device density and
   linker layout. Reserve pages explicitly in the linker script and verify the
   Blue Pill's actual flash size before writing.
3. **Circular-buffer persistence:** the RAM circular buffer and flash log need
   consistent sequence numbers, wrap handling, recovery metadata, and power-loss
   protection. The example `load_from_flash()` does not recover a wrapped log.
4. **RTC time conversion:** the example timestamp calculation assumes every month
   has 30 days and ignores leap years. Replace it with a calendar-correct conversion.
5. **RTC upload scheduling:** the example checks the schedule in the main loop; it
   does not actually configure a hardware RTC alarm. Avoid duplicate uploads across
   reset and midnight boundaries by tracking the date and scheduled event.
6. **Temperature accuracy:** the internal temperature sensor measures the MCU die,
   not ambient room temperature. Its factory calibration and ADC reference behavior
   must be handled according to the exact STM32F103 datasheet. Treat results as
   approximate and do not describe them as accurate environmental measurements.
7. **Watchdog:** `hiwdg` is referenced in the example but watchdog initialization and
   enablement are not shown. Only refresh it when it has been configured.
8. **UART CLI:** `process_command()`, receive callback/re-arming, and command parsing
   are referenced but not supplied as complete implementations.
9. **Missing helpers:** implement and test `format_timestamp()`,
   `rtc_to_unix_timestamp()`, `save_to_flash()`, `process_command()`, and all
   CubeMX initialization functions before building.
10. **Interrupt work:** keep ISRs short. Do not perform blocking UART transfers,
    flash erase/program operations, or long delays from an interrupt callback.

## Recommended verification sequence

- Build the CubeMX-generated project with no application features enabled.
- Verify UART output and LED GPIO behavior.
- Verify ADC channel 16 reads and compare with a known reference method.
- Verify the RTC calendar across reset and backup-domain loss.
- Verify timer frequency with a scope or logic analyzer.
- Test flash writes only in linker-reserved pages; power-cycle and validate recovery.
- Test scheduled uploads at accelerated test intervals before using real-time schedules.

Never flash unverified code to a board if doing so could overwrite bootloader,
calibration, or application data.
