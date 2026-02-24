# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Freematics ONE+ firmware v5 — ESP32-based vehicle telemetry firmware for [Freematics ONE+](https://freematics.com/products/freematics-one-plus/) devices. Collects OBD-II, GPS, and MEMS sensor data from vehicles and either logs locally or transmits to remote servers. Written in C++ using the Arduino framework on ESP32 via PlatformIO.

## Build System

Each subdirectory is an independent PlatformIO project. Build from within the specific project directory:

```
# Build a specific project
pio run -d telelogger

# Upload firmware
pio run -d telelogger --target upload

# Serial monitor (115200 baud for all projects)
pio device monitor -d telelogger -b 115200
```

All projects reference shared libraries at `../../libraries` (relative to each project dir) via `lib_extra_dirs` in `platformio.ini`. The shared libraries live at `../libraries/` relative to the repo root and include:
- **FreematicsPlus** — Main hardware abstraction (OBD, GNSS, MEMS sensors, cellular/WiFi modules)
- **httpd** — Lightweight embedded HTTP server
- **FreematicsOLED** — OLED display driver
- **TinyGPS** — GPS NMEA parsing (used by simple_gps_test only)

The telelogger can alternatively be built with ESP-IDF using `Kconfig.projbuild` for `menuconfig` configuration.

## Repository Structure

The repo contains two main applications and several test/utility sketches:

**Main applications:**
- `telelogger/` — Full telemetry logger with remote data transmission (the primary application)
- `datalogger/` — Local-only data logger with WiFi HTTP API for data access

**Test/utility sketches:**
- `can_sniffer/`, `simple_obd_test/`, `simple_gps_test/`, `mpu9250test/`, `sim5360test/`, `sim7600test/`, `uart_forward/`, `j1939_monitor/`

## Architecture: telelogger (primary application)

### Dual-task design
- **Main task** (`loop()` → `process()`): Collects data from OBD, GPS, MEMS sensors. Fills `CBuffer` slots and manages standby/wakeup lifecycle.
- **Telemetry task** (`telemetry()`, runs on separate FreeRTOS task created via `subtask.create()`): Manages network connections (WiFi/cellular) and transmits buffered data to the remote server.

### Producer-consumer buffer system
`CBufferManager` manages a pool of `CBuffer` slots (defined in `teleclient.h/.cpp`). The main task fills buffers (`BUFFER_STATE_FILLING` → `BUFFER_STATE_FILLED`), and the telemetry task locks and consumes them (`BUFFER_STATE_LOCKED`). With PSRAM, up to 1024 slots buffer hours of data during network outages. Without PSRAM, 32 slots are available.

### State machine
Device state is tracked via bitflags in the `State` class (`STATE_OBD_READY`, `STATE_GPS_READY`, `STATE_MEMS_READY`, `STATE_NET_READY`, `STATE_WORKING`, `STATE_STANDBY`, etc.). The main loop transitions between `STATE_WORKING` (active data collection) and standby (triggered by stationary timeout or OBD errors). Wakeup is triggered by MEMS motion detection or battery voltage jump.

### Network layer
- `TeleClientUDP` — UDP client for Freematics Hub / Traccar protocol
- `TeleClientHTTP` — HTTP(S) client implementing OsmAnd protocol
- Both support seamless WiFi ↔ cellular failover: prefers WiFi when available, falls back to cellular (SIM5360/SIM7600/SIM7070)

### Storage layer
`CStorage` base class with two paths:
- `CStorageRAM` — Serializes data into a RAM buffer for network transmission (with checksum-appended packet format: `DEVID#key:value,key:value*CHECKSUM`)
- `FileLogger` → `SDLogger` / `SPIFFSLogger` — Writes CSV data to SD card or SPIFFS flash (files at `/DATA/<id>.CSV`)

### OBD PID polling
PIDs are organized in tiers in the `obdData[]` array. Tier 1 PIDs (speed, RPM, throttle, engine load) are polled every cycle. Higher tiers are polled round-robin, one per cycle, to balance data freshness with bus bandwidth.

## Compile-time Configuration

All features are toggled via `#define` in each project's `config.h`. Key defines for telelogger:

- `ENABLE_OBD` (0/1) — OBD-II connection
- `ENABLE_MEMS` (0/1) — Motion sensor
- `GNSS` (GNSS_NONE/GNSS_INTERNAL/GNSS_EXTERNAL/GNSS_CELLULAR)
- `STORAGE` (STORAGE_NONE/STORAGE_SPIFFS/STORAGE_SD)
- `SERVER_PROTOCOL` (PROTOCOL_UDP/PROTOCOL_HTTP/PROTOCOL_HTTPS)
- `SERVER_HOST`, `SERVER_PORT` — Remote server connection
- `ENABLE_WIFI`, `ENABLE_BLE`, `ENABLE_HTTPD` — Optional subsystems
- `BOARD_HAS_PSRAM` — Enables large buffer mode

Datalogger uses similar but slightly different naming (`USE_OBD`, `USE_GNSS`, `USE_MEMS`, `ENABLE_WIFI_STATION`, `ENABLE_WIFI_AP`).

## Key Patterns

- The telelogger and datalogger have independent, parallel implementations of BLE command handling (`processBLE()`), HTTP server (`dataserver.cpp`), and data logging classes — they are not shared code.
- MEMS sensor initialization tries multiple sensor types in sequence: ICM-42627 → ICM-20948 → MPU-9250, using the first one found.
- NVS (Non-Volatile Storage) is used in telelogger to persist runtime configuration changes (APN, WiFi credentials) made via BLE commands.
- The `config.xml` in telelogger defines a schema for the Freematics Builder GUI configuration tool.
