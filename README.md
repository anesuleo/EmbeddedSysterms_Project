# Embedded Firmware Project – STM32 FreeRTOS IoT System

A real-time embedded IoT system developed on the STM32 microcontroller using FreeRTOS.
The system acquires environmental sensor data, publishes it to the Ubidots cloud platform
via MQTT over WiFi, and supports remote control through MQTT subscriptions.

## Hardware
- **Microcontroller:** STM32 (WiFi-enabled variant)
- **Sensors:** Temperature (BSP_TSENSOR), Pressure (BSP_PSENSOR), Humidity (BSP_HSENSOR)
- **Communication:** UART, WiFi (SPI), MQTT over TCP
- **Timers:** TIM6 hardware timer, RTC wakeup timer

## System Architecture

The application is built around a multi-task FreeRTOS design with five concurrent tasks,
coordinated through semaphores, a queue, an event group, and a software timer.

### Tasks

| Task | Priority | Role |
|---|---|---|
| Password Task | Highest | Waits for correct UART password before starting the system |
| Init Task | Highest | Creates all RTOS objects and application tasks, then self-deletes |
| Temperature Task | High | Publishes temperature on user button press (EXTI interrupt) |
| RTC Task | Medium | Drives MQTT yield loop and prints time every second |
| Pressure Task | Medium | Publishes pressure on TIM6 hardware timer interrupt |
| Publish Task | Low | Dequeues all sensor data and publishes to Ubidots via MQTT |

### RTOS Primitives Used

- **Binary Semaphores** – ISR-safe signalling from EXTI (button) and RTC wakeup interrupts
- **Queue** – Decouples sensor tasks from the publish task; carries typed `dataStruct` messages
- **Event Group** – UART password entry signals password task via event bit
- **Software Timer** – Humidity published automatically every 10 seconds
- **Task Notifications** – TIM6 ISR notifies pressure task directly (zero-copy, no queue needed)

## Authentication Flow

The system requires a 4-digit UART password before initialising. Characters are received
byte-by-byte via UART interrupt, assembled into a string, and validated against the stored
password using an event group bit. On success, the init task is created and the password
task self-deletes.

## Cloud Integration

- Connects to WiFi and retrieves epoch time from the network to set the RTC
- Establishes TCP (or optional TLS) connection to the Ubidots MQTT broker
- Publishes temperature, pressure, and humidity as JSON to `/v1.6/devices/anesutest`
- Subscribes to three Ubidots variables for remote control:
  - `ledonoff` – toggles onboard LED2
  - `humidity_switch` – starts/stops the humidity software timer
  - `pressure_toggle` – dynamically creates or deletes the pressure task at runtime

## Key Low-Level Concepts Demonstrated

- **ISR-safe RTOS calls** – all semaphore/notification/event group calls from ISRs use
  `FromISR` variants with `portYIELD_FROM_ISR`
- **Dynamic task management** – pressure task is deleted and recreated at runtime via
  MQTT command
- **Hardware timer interrupt → task notification** – TIM6 ISR uses
  `vTaskNotifyGiveFromISR` to wake the pressure task with minimal overhead
- **Memory management** – per-task stack sizing (500–2000 words), heap configuration
  for stable concurrent operation
- **Deterministic sampling** – RTC wakeup timer fires every second via interrupt,
  independent of task scheduling

## Project Structure
Inc/         – Header files
Src/         – Application source (userApp.c – main application logic)
Startup/     – STM32 startup and system configuration
ThreadSafe/  – Thread-safe peripheral access wrappers

## Tools & Environment
- STM32CubeIDE
- FreeRTOS (CMSIS-RTOS)
- C (C99)
- STM32 HAL Driver Library
- Ubidots MQTT broker

- 
