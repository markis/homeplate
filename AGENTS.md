# HomePlate Agent Guide

This document provides essential information for AI coding agents working on the HomePlate codebase.

## Overview

HomePlate is an ESP32-based e-ink dashboard for Inkplate 10 devices, written in C++ using the Arduino framework and PlatformIO build system. It integrates with Trmnl and Home Assistant, uses FreeRTOS for multitasking, and communicates via MQTT.

## Build System

### Technology Stack
- **Platform**: ESP32 (espressif32 @ 6.11.0)
- **Framework**: Arduino
- **Build System**: PlatformIO
- **Language**: C++ (C++11)

### Build Commands

```bash
# Build for Inkplate 10
pio run

# Build for Inkplate 10v2 (without MCP expander and touchpads)
pio run -e inkplate10v2

# Build debug version
pio run -e debug

# Clean build
pio run --target clean

# Upload to device (USB)
pio run --target upload

# Upload via OTA (WiFi) - change upload_port in platformio.ini
pio run -e ota

# Monitor serial output
pio device monitor

# Upload and monitor
pio run --target upload --target monitor
```

### Testing Commands

```bash
# Run all unit tests
pio test -v

# Run specific test environment
pio test -e native -v
```

**Running a single test**: PlatformIO doesn't natively support running individual test files. To run a single test:
1. Temporarily move or rename other test files in `test/`
2. Run `pio test -v`
3. Or use VSCode Testing UI: Testing → native → Run Test

### Update Dependencies

```bash
git pull
pio upgrade
pio pkg update
pio run --target clean
```

## Project Structure

```
src/                    # Main application code
  ├── main.cpp          # Entry point, setup() and loop()
  ├── homeplate.h       # Main header with all declarations
  ├── config.h          # User configuration (copy from config_example.h)
  ├── activity.cpp      # Activity management
  ├── mqtt.cpp          # MQTT communication
  ├── network.cpp       # WiFi and HTTP
  ├── image.cpp         # Image rendering
  ├── sleep.cpp         # Sleep management
  └── ...
lib/                    # Local libraries
  └── libhomeplate/     # Shared utility code
test/                   # Unit tests (native environment)
platformio.ini          # Build configuration
```

## Code Style Guidelines

### File Organization

1. **Headers**: Use `#pragma once` for header guards
2. **Includes**: Order matters for Arduino/ESP32:
   - ESP32/Arduino system headers first
   - External library headers second
   - Local project headers last (`#include "homeplate.h"`)
3. **Main header**: `homeplate.h` contains all project declarations and common includes

### Naming Conventions

- **Functions**: `camelCase` (e.g., `startActivity`, `getMQTTFailed`)
- **Variables**: `camelCase` (e.g., `activityCount`, `mqttClient`)
- **Constants/Macros**: `UPPER_SNAKE_CASE` (e.g., `TIME_TO_SLEEP_MIN`, `WIFI_TIMEOUT_MS`)
- **Structs/Enums**: `PascalCase` (e.g., `Activity`, `SleepScheduleSlot`, `TimeInfo`)
- **Global extern variables**: Declared in `homeplate.h`, defined in implementation files

### Types and Declarations

```cpp
// Use Arduino types where appropriate
uint, uint8_t, uint16_t, uint32_t, int32_t

// Struct initialization uses C99 designated initializers
SleepScheduleSlot slot = {
    .start_dow = 1,
    .start_hour = 8,
    .start_minute = 0,
    .end_dow = 5,
    .end_hour = 17,
    .end_minute = 0,
    .sleep_in_seconds = 300
};

// Enums for activity states
enum Activity {
    NONE,
    HomeAssistant,
    Trmnl,
    // ...
};
```

### Formatting

- **Indentation**: 4 spaces (no tabs)
- **Braces**: K&R style (opening brace on same line for functions)
- **Line length**: Approximately 120 characters (flexible)
- **Comments**: C++ style `//` for single-line, `/* */` for multi-line

```cpp
void functionName()
{
    if (condition)
    {
        doSomething();
    }
    else
    {
        doSomethingElse();
    }
}
```

### FreeRTOS Patterns

```cpp
// Task creation
xTaskCreate(taskFunction, "TaskName", stackSize, params, priority, &taskHandle);

// Mutex usage
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();
if (xSemaphoreTake(mutex, timeout) == pdTRUE) {
    // Critical section
    xSemaphoreGive(mutex);
}

// Queue operations
QueueHandle_t queue = xQueueCreate(size, sizeof(Type));
xQueueSend(queue, &item, timeout);
xQueueReceive(queue, &item, timeout);

// Delays
vTaskDelay(milliseconds / portTICK_PERIOD_MS);
```

### Error Handling

- Use `Serial.printf()` for logging with prefixes: `[MODULE]`, `[MODULE][ERROR]`
- Check return values from critical functions (WiFi, MQTT, I2C operations)
- Handle failures gracefully - device runs on battery and sleeps

```cpp
if (!WiFi.isConnected()) {
    Serial.printf("[NETWORK][ERROR] WiFi connection failed\n");
    return false;
}
```

### Memory Management

- **PSRAM**: Enabled via `-DBOARD_HAS_PSRAM` flag
- **RTC Memory**: Use `RTC_DATA_ATTR` for persistent data across deep sleep
- **Stack monitoring**: Debug build includes stack overflow detection
- **Heap**: Be mindful - ESP32 has limited RAM

```cpp
RTC_DATA_ATTR uint bootCount = 0;  // Persists through deep sleep
```

### Resource Protection

```cpp
// Use macros for I2C, SPI, and display access
i2cStart();      // Takes mutex
// ... I2C operations
i2cEnd();        // Releases mutex

displayStart();  // Takes mutex
// ... Display operations
displayEnd();    // Releases mutex

spiStart();      // Takes mutex
// ... SPI operations
spiEnd();        // Releases mutex
```

## Configuration

- Copy `src/config_example.h` to `src/config.h` before building
- All user-configurable settings in `config.h`
- Optional: Copy `src/config_example.cpp` to `src/config.cpp` for variable sleep schedules

## Common Patterns

### Adding a New Activity

1. Add enum value to `Activity` in `homeplate.h`
2. Implement activity function (typically in separate .cpp file)
3. Add case in `runActivities()` in `activity.cpp`
4. Declare function in `homeplate.h`

### MQTT Topics

- Discovery: `homeassistant/sensor/{MQTT_NODE_ID}/{topic}`
- Commands: `homeplate/{MQTT_NODE_ID}/activity/run`
- Use macros: `mqtt_base_sensor()`, `mqtt_unique_id()`

### Debug Output

```cpp
Serial.printf("[MODULE] message with %s\n", variable);
```

## Important Notes

- **Deep Sleep**: Device enters deep sleep to conserve battery; state must persist in RTC memory
- **Multithreading**: Uses FreeRTOS tasks with mutexes for I2C, SPI, and display resources
- **E-Ink Display**: Slow refresh (~1-2 seconds); minimize updates
- **Battery Life**: Target is 1+ month; optimize for power efficiency
- **Touchpads**: May be disabled on v2 or if too sensitive
- **OTA Updates**: First flash requires USB; subsequent updates can be OTA

## Dependencies

See `platformio.ini` for exact versions:
- Inkplate-Arduino-library
- NTPClient
- ESP32Time
- Timezone
- QRCode
- AsyncMqttClient
- ArduinoJson

## Board Variants

- `ARDUINO_INKPLATE10`: Original Inkplate 10 with touchpads
- `ARDUINO_INKPLATE10V2`: Version 2 without MCP expander
