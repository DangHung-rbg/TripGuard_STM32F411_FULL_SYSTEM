# TripGuard AI — Multi-Node Monitoring & Alert System

> **VEDC Semifinalist** | Multitasking **STM32F411 + FreeRTOS** firmware, **ESP32-C3/WROOM** wireless nodes (BLE Mesh + Wi-Fi/MQTT), **Raspberry Pi 4** vision gateway, and **ThingsBoard** real-time telemetry dashboard.

---

## System Overview

TripGuard is an end-to-end embedded safety monitoring and alerting system designed around an **STM32F411CEU6 (BlackPill, 96 MHz)** central controller running **FreeRTOS**. It coordinates multi-sensor detection, edge vision verification on Raspberry Pi 4, cellular/MQTT cloud alerts, and safe power management.

### Architecture

```text
[ESP32-C3 Rear Pod + HLK-LD2410 Radar] ──┐
                                         ├─(BLE Mesh)─► [ESP32-WROOM Gateway] ─(SPI2)─► ┌──────────────────────────┐
[ESP32-C3 SOS Remote] ───────────────────┘                                              │   STM32F411CEU6 (96 MHz) │
                                                                                        │   FreeRTOS Multitasking  │
[NEO-M8L GPS] ─────────(USART1 9600 RX IRQ)────────────────────────────────────────────►│   6-State Safety FSM     │
[SOS / ACK Buttons] ───(EXTI Falling + Debounce)───────────────────────────────────────►│                          │
                                                                                        └────┬────────┬────────┬───┘
                                                                        (USART6 DMA 115200)  │        │        │ (PWM 50Hz / GPIO)
                                                                        CRC16 + ACK + Retry  │        │        ▼
                                                                                             ▼        │  [360° Camera Servo]
                                                                                     [Raspberry Pi 4] │  [JQ8900 Audio Alert]
                                                                                     (Vision + 4G/TB) │
                                                                                                      ▼ (USART2 DMA 9600)
                                                                                                [SIM A7670 4G]
                                                                                              (SMS / Call / MQTT)
```

---

## My Role & Contributions

As the **Embedded / Firmware Developer** on the VEDC team, I was responsible for:
- Designing and implementing the **STM32F411 + FreeRTOS** multitasking firmware (STM32CubeIDE/HAL) and the 6-state safety FSM.
- Developing the **UART DMA RX-to-IDLE (`PiLink`)** framing protocol (CRC16, sequence numbers, ACK/retries) and safe Raspberry Pi shutdown handshake.
- Integrating hardware peripherals (NEO-M8L GPS, SPI2 slave, PWM servo, JQ8900 audio, EXTI buttons) and performing hardware bring-up/debugging with **ST-Link/SWD, Logic Analyzer, and Multimeter**.

---

## Key Technical Highlights

- **FreeRTOS Multitasking Architecture:** Dedicated tasks (`Safety`, `Cellular`, `GPS`, `Telemetry`, `Audio`, `Health`) with single-owner resource queues to prevent race conditions.
- **Reliable Binary/Framed UART (`PiLink`):** USART6 @ `115200 8N1` using **DMA RX-to-IDLE**, fragmented frames (`≤128 bytes`), **CRC16**, sequence numbers, **ACK**, and bounded retries (`3×`), plus a safe **Raspberry Pi shutdown handshake**.
- **6-State Safety FSM:** `BOOT → SELF_TEST → STANDBY → WAIT_REAR_CONFIRM → ARM_DELAY → ACTIVE` with geofence/low-speed GPS triggers and occupancy timeout handling.
- **Multi-Node ESP32 Ecosystem (ESP-IDF 6.1):**
  - `ESP32_Rear_Pod_LD2410/` — HLK-LD2410 millimeter-wave radar node
  - `ESP32_C3_SOS_Remote/` — wireless SOS trigger node
  - `ESP32_WROOM_Gateway/` — BLE Mesh / MQTT gateway bridging to STM32 via SPI2
- **Cloud & Dashboard:** JSON telemetry & RPC control integrated with **ThingsBoard** (`ThingsBoard_Dashboard/TripGuard_Full_System_Dashboard.json`).

---

## Hardware Pinout Summary (STM32F411CEU6)

| Peripheral | STM32F411 Pins | Interface / Config |
|---|---|---|
| **Raspberry Pi 4 (`PiLink`)** | `PA11` (TX), `PA12` (RX) | USART6, `115200 8N1`, DMA RX-to-IDLE |
| **SIM A7670 (4G/SMS/MQTT)** | `PA2` (TX), `PA3` (RX) | USART2, `9600 8N1`, DMA RX-to-IDLE |
| **NEO-M8L GPS** | `PA9` (TX), `PA10` (RX) | USART1, `9600 8N1`, RX Interrupt |
| **ESP32-WROOM Gateway** | SPI2 | SPI Slave link |
| **360° Camera Servo** | `PA6` (`TIM3_CH1`) | PWM `50 Hz` (external 5V supply) |
| **JQ8900 Audio Module** | `PB0` (IO1), `PB12` (BUSY) | Active-LOW trigger (200 ms) + status input |
| **SOS / ACK Buttons** | `PB1` (SOS), `PB10` (ACK) | EXTI falling edge, internal pull-up |
| **Debug** | `PA13` (SWDIO), `PA14` (SWCLK) | ST-Link / SWD |

---

## Verification & Footprint

Automated build and static invariant verification (see [`TRIPGUARD_TEST_REPORT.md`](TRIPGUARD_TEST_REPORT.md)):

| Metric | Result |
|---|---|
| **STM32 Debug ELF Build** | PASS — 0 errors, 0 warnings |
| **Memory Footprint (`text / data / bss`)** | `100,704 / 488 / 62,544 bytes` |
| **Firmware Invariant Suite** | **95 / 95 PASS** (`python tools/verify_tripguard_invariants.py`) |

---

## Repository Structure

- `Core/`, `Drivers/`, `Middlewares/` — STM32F411 FreeRTOS firmware (STM32CubeIDE / HAL)
- `STM32_GPS_4G/` — Standalone STM32 GPS + 4G firmware project
- `ESP32_C3_SOS_Remote/`, `ESP32_Rear_Pod_LD2410/`, `ESP32_WROOM_Gateway/` — ESP-IDF 6.1 node firmwares
- `raspberry_pi/` — Raspberry Pi companion scripts
- `ThingsBoard_Dashboard/` — Dashboard JSON export & import guide
- `tools/` — Automated invariant verification scripts

---

## Build Instructions

- **STM32 Firmware:** Open `TripGuard_STM32F411_RTOS.ioc` in **STM32CubeIDE**, configure credentials locally (APN, MQTT broker, token), and build/flash via **ST-Link**.
- **ESP32 Nodes:** Open **ESP-IDF 6.1 PowerShell**, `cd` into the target device directory, and run `.\build.ps1`.
- **Detailed Vietnamese Guides:** [`README_FULL_SYSTEM_VI.md`](README_FULL_SYSTEM_VI.md) · [`TRIPGUARD_POWER_MANAGEMENT.md`](TRIPGUARD_POWER_MANAGEMENT.md) · [`TRIPGUARD_ALL_CODE_FLOW_SCENARIOS.md`](TRIPGUARD_ALL_CODE_FLOW_SCENARIOS.md)
