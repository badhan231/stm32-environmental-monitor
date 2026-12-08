# Environmental Monitor with Timer-Triggered Data Logging and RTC Scheduled Uploads

**Author:** Badhan Md Mosanna (ID: 2330130223)  
**Course:** Comprehensive Practice of Embedded System  
**Platform:** STM32F103C8T6 (Blue Pill)

---

## 📋 Project Overview

A remote environmental monitoring station built on the STM32F103C8T6 microcontroller that continuously monitors ambient temperature using the **internal STM32 temperature sensor** (no external sensor required), logs timestamped readings to Flash memory at **1-minute intervals**, and automatically uploads accumulated data to a PC terminal at **user-configurable scheduled times** (e.g., 8:00 AM, 1:00 PM, 6:00 PM).

### 🎯 Real-World Applications
- **Greenhouse farming** — track temperature trends for crop health
- **Server room administration** — prevent overheating
- **Research laboratories** — log environmental conditions over long periods

### ✨ Key Features
| Feature | Description |
|---|---|
| ⏱️ Timer-based sampling | TIM3 generates a precise 1-minute interrupt |
| 🌡️ Internal temperature sensor | ADC Channel 16 — zero external wiring |
| 💾 Persistent logging | Timestamped entries saved to Flash (circular buffer) |
| 📅 RTC scheduled uploads | Automatic data upload at 3 customizable hours |
| 🖥️ Serial CLI | View logs, change schedule, force uploads via UART |
| 🔔 LED status indicators | Green = sampling, Blue = upload, Red = error |

---

## 🧩 System Block Diagram

```
┌─────────────────────────────────────────────┐
│  [STM32 Internal Temp Sensor]               │
│          │                                  │
│          ▼                                  │
│   ADC Channel 16                            │
│          │                                  │
│          ▼                                  │
│  ┌───────────────────────────────┐          │
│  │       STM32F103C8T6           │          │
│  │  ┌─────────┐  ┌─────────┐     │          │
│  │  │  TIM3   │  │   RTC   │     │          │
│  │  │(1-min)  │  │(Alarm)  │     │          │
│  │  └────┬────┘  └────┬────┘     │          │
│  │       └─────┬──────┘          │          │
│  │             ▼                 │          │
│  │     ┌──────────────┐          │          │
│  │     │ FLASH Memory │          │          │
│  │     │ (log buffer) │          │          │
│  │     └──────┬───────┘          │          │
│  │            ▼                  │          │
│  │     ┌──────────────┐          │          │
│  │     │   USART2     │          │          │
│  │     │ (upload+CLI) │          │          │
│  │     └──────┬───────┘          │          │
│  │            ▼                  │          │
│  │     ┌──────────────┐          │          │
│  │     │  GPIO LEDs   │          │          │
│  │     └──────────────┘          │          │
│  └───────────────────────────────┘          │
│                    │                        │
└────────────────────┼────────────────────────┘
                     ▼
              ┌─────────────┐
              │ PC Terminal │
              │  (Monitor)  │
              └─────────────┘
```

---

## 🔧 Hardware Requirements

| Component | Specification | Function | Connection |
|---|---|---|---|
| STM32 Board | STM32F103C8T6 "Blue Pill" | Main controller | — |
| Internal temp sensor | Built into STM32 | Measures MCU temperature | ADC Channel 16 |
| LEDs | 3× (Green, Blue, Red) | Status indicators | PA5, PA6, PA7 |
| Resistors | 3× 220Ω | LED current limiting | — |
| USB-UART | CP2102 / CH340 | PC communication | PA2 (TX), PA3 (RX) |

> **Note:** No external sensor is required — the STM32's internal temperature sensor is sufficient for demonstration and learning.

---

## ⚙️ CubeMX Configuration

| Peripheral | Configuration | Key Settings |
|---|---|---|
| RCC | HSE = Crystal/Ceramic | 72 MHz system clock |
| RTC | Activated with Calendar | LSE = 32.768 kHz |
| ADC1 | Channel 16 (Temp Sensor), 12-bit | Sampling time = 239.5 cycles |
| TIM3 | Timebase, Period = 60 s | Prescaler = 7200−1, Period = 60000−1 |
| USART2 | Asynchronous | 115200 baud, 8N1 |
| GPIO | PA5, PA6, PA7 = Output | Push-pull, High speed |
| NVIC | TIM3 global interrupt enabled | Priority = 1 |
| RTC Alarm | Alarm A enabled | Interrupt priority = 2 |

---

## 💻 Firmware Architecture

### Source Files

```
Core/
├── Inc/
│   └── main.h
└── Src/
    ├── main.c
    ├── stm32f1xx_it.c
    └── stm32f1xx_hal_msp.c
```

### Definitions & Data Structures

```c
/* ---------- System Definitions ---------- */
#define LOG_INTERVAL_SECONDS   60      // Sample every 60 seconds
#define MAX_LOG_ENTRIES        720     // 12 hours of data (720 minutes)
#define ADC_SAMPLES_PER_READ   10      // Oversampling for noise reduction

/* ---------- RTC Upload Schedule (24-hour format) ---------- */
#define UPLOAD_HOUR_1   8      // 8:00 AM  — Morning report
#define UPLOAD_HOUR_2   13     // 1:00 PM  — Afternoon report
#define UPLOAD_HOUR_3   18     // 6:00 PM  — Evening report

/* ---------- Internal Temperature Sensor Calibration (STM32F103) ----------
 * Reference: STM32F103x8/B datasheet, Section 5.3.21
 *   V25      = 1.43 V (typical voltage at 25 °C)
 *   Avg_Slope = 4.3 mV/°C (typical)
 */
#define VREF_INT        3300   // Internal reference voltage (mV)
#define ADC_RESOLUTION  4095   // 12-bit ADC (0–4095)
#define V25             1430   // 1.43 V in mV at 25 °C
#define AVG_SLOPE       43     // 4.3 mV/°C × 10

/* ---------- Data Structure (Single Log Entry) ---------- */
typedef struct {
    uint32_t timestamp;      // Unix timestamp (seconds since 2000-01-01)
    int16_t  temperature;    // Temperature in °C × 10 (e.g. 235 = 23.5 °C)
    uint8_t  uploaded;       // Flag: 1 = already uploaded to PC
    uint8_t  reserved;       // Padding for alignment
} LogEntry_t;                // Total size: 8 bytes
```

### Global Variables

```c
// Timer and sampling control
volatile uint8_t  sampling_flag  = 0;
volatile uint32_t sample_counter = 0;

// Current sensor reading
int16_t current_temperature = 0;      // Temp in °C × 10

// Log storage (circular buffer in RAM)
LogEntry_t log_buffer[MAX_LOG_ENTRIES];
uint16_t   log_write_index = 0;
uint16_t   log_count       = 0;

// RTC time storage
RTC_TimeTypeDef current_time;
RTC_DateTypeDef current_date;

// Upload schedule tracking
uint8_t upload_hours[3] = {UPLOAD_HOUR_1, UPLOAD_HOUR_2, UPLOAD_HOUR_3};
uint8_t last_upload_hour = 255;       // Avoid duplicate uploads

// UART command buffer
char uart_rx_buffer[64];
volatile uint8_t uart_command_ready = 0;

// Flash storage location (reserved area after firmware)
#define FLASH_DATA_START  0x0800F000
#define FLASH_PAGE_SIZE   1024        // 1 KB per page
```

---

### 1️⃣ Timer Interrupt — 1-Minute Sampling

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM3) {
        sampling_flag = 1;
        sample_counter++;

        // Toggle Green LED (heartbeat)
        HAL_GPIO_TogglePin(GREEN_LED_GPIO_Port, GREEN_LED_Pin);

        // Refresh watchdog if enabled
        HAL_IWDG_Refresh(&hiwdg);
    }
}
```

> **Design note:** The ISR does minimal work (sets a flag, toggles an LED). The main loop performs the actual ADC read and logging — keeping interrupt latency low.

---

### 2️⃣ Temperature Sensor Reading (ADC with Oversampling)

```c
void read_temperature_sensor(void)
{
    uint32_t adc_sum     = 0;
    uint32_t adc_average = 0;
    int16_t  temp_celsius_x10 = 0;

    // Oversample for noise reduction
    for (int i = 0; i < ADC_SAMPLES_PER_READ; i++) {
        HAL_ADC_Start(&hadc1);

        if (HAL_ADC_PollForConversion(&hadc1, 100) == HAL_OK) {
            adc_sum += HAL_ADC_GetValue(&hadc1);
        }

        HAL_ADC_Stop(&hadc1);
        HAL_Delay(5);
    }

    adc_average = adc_sum / ADC_SAMPLES_PER_READ;

    // ADC → voltage (mV)
    uint32_t voltage_mv = (adc_average * VREF_INT) / ADC_RESOLUTION;

    // Voltage → temperature (integer math, no float library)
    if (voltage_mv <= V25) {
        // Temperature >= 25 °C
        temp_celsius_x10 = 250 + ((V25 - voltage_mv) * 100) / AVG_SLOPE;
    } else {
        // Temperature < 25 °C
        temp_celsius_x10 = 250 - ((voltage_mv - V25) * 100) / AVG_SLOPE;
    }

    current_temperature = temp_celsius_x10;

    // Debug output
    char debug_msg[80];
    sprintf(debug_msg, "[DEBUG] ADC: %lu, mV: %lu, Temp: %d.%d°C\r\n",
            adc_average, voltage_mv,
            current_temperature / 10, abs(current_temperature % 10));
    HAL_UART_Transmit(&huart2, (uint8_t *)debug_msg, strlen(debug_msg), 100);
}

/* Alternate: convert ADC value directly to temperature */
int16_t adc_to_temperature(uint32_t adc_value)
{
    int32_t voltage  = (adc_value * VREF_INT) / ADC_RESOLUTION;
    int32_t temp_x10 = 250;   // Start at 25.0 °C

    if (voltage <= V25) {
        temp_x10 = 250 + ((V25 - voltage) * 100) / AVG_SLOPE;
    } else {
        temp_x10 = 250 - ((voltage - V25) * 100) / AVG_SLOPE;
    }

    return (int16_t)temp_x10;
}
```

> **Highlights:** 10-sample oversampling reduces electrical noise; integer math avoids the floating-point library; calibration constants come directly from the STM32 datasheet.

---

### 3️⃣ Logging Function (Store Data with Timestamp)

```c
void log_current_reading(void)
{
    LogEntry_t new_entry;

    // Read current RTC time
    HAL_RTC_GetTime(&hrtc, &current_time, RTC_FORMAT_BIN);
    HAL_RTC_GetDate(&hrtc, &current_date, RTC_FORMAT_BIN);

    // Build entry
    new_entry.timestamp   = rtc_to_unix_timestamp(&current_time, &current_date);
    new_entry.temperature = current_temperature;
    new_entry.uploaded    = 0;
    new_entry.reserved    = 0;

    // Store in RAM circular buffer
    log_buffer[log_write_index] = new_entry;
    log_write_index = (log_write_index + 1) % MAX_LOG_ENTRIES;

    if (log_count < MAX_LOG_ENTRIES) {
        log_count++;
    }

    // Persist to Flash periodically (every 10 entries to reduce wear)
    if (log_count % 10 == 1 || log_count == 1) {
        save_to_flash(&new_entry);
    }

    // UART notification
    char log_msg[100];
    sprintf(log_msg, "[LOG] %02d:%02d:%02d | Temp: %d.%d°C\r\n",
            current_time.Hours, current_time.Minutes, current_time.Seconds,
            current_temperature / 10, abs(current_temperature % 10));
    HAL_UART_Transmit(&huart2, (uint8_t *)log_msg, strlen(log_msg), 100);

    // Flash Blue LED to indicate logging event
    HAL_GPIO_WritePin(BLUE_LED_GPIO_Port, BLUE_LED_Pin, GPIO_PIN_SET);
    HAL_Delay(30);
    HAL_GPIO_WritePin(BLUE_LED_GPIO_Port, BLUE_LED_Pin, GPIO_PIN_RESET);
}

/* RTC → Unix-like timestamp (seconds since 2000-01-01) */
uint32_t rtc_to_unix_timestamp(RTC_TimeTypeDef *time, RTC_DateTypeDef *date)
{
    uint32_t timestamp = 0;

    timestamp += (date->Year)          * 31536000UL;   // 365 days
    timestamp += (date->Month - 1)     * 2592000UL;    // 30 days
    timestamp += (date->Date  - 1)     * 86400UL;
    timestamp += time->Hours           * 3600UL;
    timestamp += time->Minutes         * 60UL;
    timestamp += time->Seconds;

    return timestamp;
}
```

> **Note:** The timestamp calculation is simplified for demonstration. For production use, employ a proper date/time library (leap-year aware).

---

### 4️⃣ Flash Storage (Persistent Backup)

```c
void save_to_flash(LogEntry_t *entry)
{
    static uint16_t flash_entry_count = 0;
    uint32_t flash_address = FLASH_DATA_START + (flash_entry_count * sizeof(LogEntry_t));

    // Wrap around when reserved area is exhausted
    if (flash_address >= (FLASH_DATA_START + (MAX_LOG_ENTRIES * sizeof(LogEntry_t)))) {
        flash_entry_count = 0;
        flash_address = FLASH_DATA_START;
    }

    HAL_FLASH_Unlock();

    // Erase page at the start of each new page
    if ((flash_entry_count * sizeof(LogEntry_t)) % FLASH_PAGE_SIZE == 0) {
        FLASH_EraseInitTypeDef erase = {0};
        uint32_t page_error = 0;

        erase.TypeErase   = FLASH_TYPEERASE_PAGES;
        erase.PageAddress = flash_address;
        erase.NbPages     = 1;

        if (HAL_FLASHEx_Erase(&erase, &page_error) != HAL_OK) {
            HAL_GPIO_WritePin(RED_LED_GPIO_Port, RED_LED_Pin, GPIO_PIN_SET);
            HAL_FLASH_Lock();
            return;
        }
    }

    // Program the entry as 64-bit words
    uint64_t *data_ptr = (uint64_t *)entry;
    for (int i = 0; i < sizeof(LogEntry_t) / 8; i++) {
        if (HAL_FLASH_Program(FLASH_TYPEPROGRAM_DOUBLEWORD,
                              flash_address + (i * 8), data_ptr[i]) != HAL_OK) {
            HAL_GPIO_WritePin(RED_LED_GPIO_Port, RED_LED_Pin, GPIO_PIN_SET);
            break;
        }
    }

    HAL_FLASH_Lock();
    flash_entry_count++;

    // Report error if Red LED is set
    if (HAL_GPIO_ReadPin(RED_LED_GPIO_Port, RED_LED_Pin) == GPIO_PIN_SET) {
        char error_msg[] = "[ERROR] Flash write failed!\r\n";
        HAL_UART_Transmit(&huart2, (uint8_t *)error_msg, strlen(error_msg), 100);
    }
}

/* Restore log buffer after power cycle (optional) */
void load_from_flash(void)
{
    uint32_t flash_address = FLASH_DATA_START;
    LogEntry_t *entry_ptr;
    uint16_t index = 0;

    while (index < MAX_LOG_ENTRIES &&
           flash_address < (FLASH_DATA_START + (MAX_LOG_ENTRIES * sizeof(LogEntry_t)))) {

        entry_ptr = (LogEntry_t *)flash_address;

        if (entry_ptr->timestamp > 0) {
            log_buffer[index] = *entry_ptr;
            index++;
            log_count++;
        } else {
            break;   // First empty entry found
        }

        flash_address += sizeof(LogEntry_t);
    }

    log_write_index = index;

    char load_msg[80];
    sprintf(load_msg, "[INFO] Loaded %d entries from Flash\r\n", log_count);
    HAL_UART_Transmit(&huart2, (uint8_t *)load_msg, strlen(load_msg), 100);
}
```

---

### 5️⃣ RTC Alarm & Scheduled Uploads

```c
/* RTC alarm callback — triggered at scheduled upload times */
void HAL_RTC_AlarmEventCallback(RTC_HandleTypeDef *hrtc)
{
    char alarm_msg[] = "[ALARM] Scheduled upload triggered!\r\n";
    HAL_UART_Transmit(&huart2, (uint8_t *)alarm_msg, strlen(alarm_msg), 100);

    upload_all_unuploaded();
}

/* Check current time against schedule (called from main loop) */
void check_and_upload_scheduled(void)
{
    HAL_RTC_GetTime(&hrtc, &current_time, RTC_FORMAT_BIN);
    uint8_t current_hour   = current_time.Hours;
    uint8_t current_minute = current_time.Minutes;

    for (int i = 0; i < 3; i++) {
        // Match hour AND minute 0–5 (avoid multiple triggers in the same hour)
        if (current_hour == upload_hours[i] && current_minute < 5) {
            if (last_upload_hour != current_hour) {
                last_upload_hour = current_hour;

                char schedule_msg[100];
                sprintf(schedule_msg, "[SCHEDULE] %02d:00 — Uploading data...\r\n",
                        current_hour);
                HAL_UART_Transmit(&huart2, (uint8_t *)schedule_msg,
                                  strlen(schedule_msg), 100);

                upload_all_unuploaded();
            }
            break;
        }
    }

    // Reset last_upload_hour once we leave the scheduled window
    if (last_upload_hour != 255) {
        uint8_t still_in_schedule = 0;
        for (int i = 0; i < 3; i++) {
            if (current_hour == upload_hours[i] && current_minute < 5) {
                still_in_schedule = 1;
                break;
            }
        }
        if (!still_in_schedule && current_minute > 10) {
            last_upload_hour = 255;
        }
    }
}
```

---

### 6️⃣ Upload Functions (USART to PC)

```c
void upload_all_unuploaded(void)
{
    uint16_t upload_count = 0;
    char header[] = "\r\n========== ENVIRONMENTAL DATA REPORT ===========\r\n";
    HAL_UART_Transmit(&huart2, (uint8_t *)header, strlen(header), 100);

    // Report header
    HAL_RTC_GetTime(&hrtc, &current_time, RTC_FORMAT_BIN);
    HAL_RTC_GetDate(&hrtc, &current_date, RTC_FORMAT_BIN);

    char time_header[100];
    sprintf(time_header, "Report Time: %02d/%02d/%04d %02d:%02d:%02d\r\n",
            current_date.Date, current_date.Month, 2000 + current_date.Year,
            current_time.Hours, current_time.Minutes, current_time.Seconds);
    HAL_UART_Transmit(&huart2, (uint8_t *)time_header, strlen(time_header), 100);

    char col_header[] = "Index | Timestamp | Temperature (°C)\r\n";
    char separator[]  = "------------------\r\n";
    HAL_UART_Transmit(&huart2, (uint8_t *)col_header, strlen(col_header), 100);
    HAL_UART_Transmit(&huart2, (uint8_t *)separator, strlen(separator), 100);

    // Upload unuploaded entries
    for (uint16_t i = 0; i < log_count; i++) {
        if (log_buffer[i].uploaded == 0) {
            char timestamp_str[30];
            format_timestamp(log_buffer[i].timestamp, timestamp_str,
                             sizeof(timestamp_str));

            char line[80];
            sprintf(line, "%5d | %s | %d.%d°C\r\n",
                    i, timestamp_str,
                    log_buffer[i].temperature / 10,
                    abs(log_buffer[i].temperature % 10));
            HAL_UART_Transmit(&huart2, (uint8_t *)line, strlen(line), 100);

            log_buffer[i].uploaded = 1;
            upload_count++;
        }
    }

    char footer[100];
    sprintf(footer, "Total uploaded: %d entries\r\n", upload_count);
    HAL_UART_Transmit(&huart2, (uint8_t *)footer, strlen(footer), 100);

    char end_line[] = "==================================================\r\n\r\n";
    HAL_UART_Transmit(&huart2, (uint8_t *)end_line, strlen(end_line), 100);

    // Rapid Blue LED flash to confirm upload
    for (int flash = 0; flash < 3; flash++) {
        HAL_GPIO_WritePin(BLUE_LED_GPIO_Port, BLUE_LED_Pin, GPIO_PIN_SET);
        HAL_Delay(100);
        HAL_GPIO_WritePin(BLUE_LED_GPIO_Port, BLUE_LED_Pin, GPIO_PIN_RESET);
        HAL_Delay(100);
    }
}

/* Upload only the most recent reading */
void upload_latest_data(void)
{
    if (log_count == 0) {
        char msg[] = "[INFO] No data logged yet.\r\n";
        HAL_UART_Transmit(&huart2, (uint8_t *)msg, strlen(msg), 100);
        return;
    }

    uint16_t last_idx = (log_write_index - 1 + MAX_LOG_ENTRIES) % MAX_LOG_ENTRIES;
    LogEntry_t *latest = &log_buffer[last_idx];

    char timestamp_str[30];
    format_timestamp(latest->timestamp, timestamp_str, sizeof(timestamp_str));

    char msg[150];
    sprintf(msg, "\r\n[LATEST] %s | Temperature: %d.%d°C\r\n\r\n",
            timestamp_str,
            latest->temperature / 10,
            abs(latest->temperature % 10));

    HAL_UART_Transmit(&huart2, (uint8_t *)msg, strlen(msg), 100);
    latest->uploaded = 1;
}
```

---

### 7️⃣ Main Loop

```c
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    MX_GPIO_Init();
    MX_ADC1_Init();
    MX_RTC_Init();
    MX_TIM3_Init();
    MX_USART2_UART_Init();

    HAL_TIM_Base_Start_IT(&htim3);
    HAL_UART_Receive_IT(&huart2, (uint8_t *)uart_rx_buffer, 1);

    load_from_flash();   // Restore persisted entries

    char boot_msg[] = "\r\n[BOOT] Environmental Monitor ready.\r\n";
    HAL_UART_Transmit(&huart2, (uint8_t *)boot_msg, strlen(boot_msg), 100);

    while (1) {
        // 1-minute sampling
        if (sampling_flag) {
            sampling_flag = 0;
            read_temperature_sensor();
            log_current_reading();
        }

        // Scheduled uploads
        check_and_upload_scheduled();

        // Handle UART CLI commands
        if (uart_command_ready) {
            uart_command_ready = 0;
            process_command(uart_rx_buffer);
            memset(uart_rx_buffer, 0, sizeof(uart_rx_buffer));
        }

        HAL_Delay(10);
    }
}
```

---

## 📟 Serial CLI Commands

| Command | Description |
|---|---|
| `help` | Print available commands |
| `latest` | Show most recent reading |
| `upload` | Force upload of all unuploaded data |
| `stats` | Show system statistics (log count, uptime, etc.) |
| `schedule HH MM HH MM HH MM` | Update the 3 daily upload hours |
| `status` | Show current RTC time and scheduled hours |

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/stm32-environmental-monitor.git
   cd stm32-environmental-monitor
   ```

2. **Open in STM32CubeIDE:**
   - `File → Import → Existing Projects into Workspace`
   - Select the cloned folder

3. **Configure the build:**
   - Target: STM32F103C8Tx
   - Debugger: ST-Link (SWD)

4. **Flash the firmware** to the Blue Pill board.

5. **Connect the USB-UART module** (PA2 → RX, PA3 → TX) and open a serial terminal at **115200 8N1**.

6. **Power on** — you should see:
   ```
   [BOOT] Environmental Monitor ready.
   [LOG] 14:32:01 | Temp: 23.5°C
   ```

---

## 📁 Project Structure

```
stm32-environmental-monitor/
├── Core/
│   ├── Inc/
│   └── Src/
├── Drivers/
│   ├── CMSIS/
│   └── STM32F1xx_HAL_Driver/
├── .ioc                          # CubeMX project file
├── STM32F103C8TX_FLASH.ld
├── README.md
└── LICENSE
```

---

## 🛠️ Technical Highlights

- **Oversampling & noise reduction** — 10 ADC samples averaged per reading
- **Integer-only math** — no floating-point library dependency
- **Flash wear leveling** — circular buffer avoids excessive page erases
- **Non-blocking ISR design** — sensor read deferred to the main loop
- **Graceful error handling** — Red LED + UART error message on Flash failure
- **Persistent logging** — survives power cycles via `load_from_flash()`

---

## 🔮 Future Improvements

- [ ] Add an external LM35 / DHT22 for real environmental readings
- [ ] Implement a proper leap-year-aware timestamp converter
- [ ] Add a FATFS filesystem on an SD card
- [ ] Add an ESP8266 module for Wi-Fi / MQTT upload
- [ ] Add a low-power sleep mode between samples

---

## 📄 License

This project is released under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## 👤 Author

**Badhan Md Mosanna**  
Student ID: 2330130223  
School of Artificial Intelligence & Computer Science  
Course: Comprehensive Practice of Embedded System

---

> **Acknowledgements:** Project concept originally inspired by coursework supervised by Lu Chunhong (Lucy). Re-implemented and documented for this portfolio.