# Dual-MCU Industrial Thermal & Process Controller

A custom-designed industrial controller PCB built around a **dual-MCU architecture (STM32 + ESP32)** for high-temperature thermal equipment, process automation, and remote telemetry. 

The board handles precision temperature acquisition across wide thermal ranges, isolated industrial communications, local HMI control, and high-power actuator switching.

---

## Key Hardware Features

* **Dual-MCU Compute Core:**
  * **Real-time Control (`STM32`):** Deterministic PID loop execution, sensor polling over SPI, safety interlocks, and actuator switching.
  * **Connectivity & Telemetry (`ESP32`):** Wi-Fi / BLE stack for wireless monitoring, OTA updates, and cloud/local network integration without affecting real-time control loops.
* **Dual-Channel Precision Temperature Acquisition:**
  * **High-Temperature Channel (`MAX6675`):** K-Type thermocouple interface with cold-junction compensation (up to +1024 °C).
  * **High-Accuracy Channel (`MAX31865`):** RTD (`PT100`) converter over SPI for precision measurements in lower/medium temperature ranges.
* **Power Distribution & Efficiency:**
  * Dual independent synchronous step-down DC-DC converters fed directly from a `12V DC` industrial rail:
    * **`TPS54302DDCR` (3.3V / 3A):** Dedicated rail for STM32 and ESP32, providing sufficient current headroom for Wi-Fi peak transients.
    * **`AP63205WU-7` (5V / 2A):** Dedicated rail for peripheral logic, USB Host, and external sensors.
* **Industrial & User Interfaces:**
  * **RS-485 (`MAX3485`):** Half-duplex industrial bus for Modbus RTU integration.
  * **USB Host (`Type-A`):** Data logging and firmware/profile loading via external USB flash drives.
  * **HMI Interface (`UART`):** Dedicated port for an external touch display.
  * **External Storage:** On-board `SPI Flash` for non-volatile parameter and log storage.
* **Power & Actuator Stage:**
  * Relay driver array (`ULN2803`) controlling mechanical relays for auxiliary loads (cooling fans, chamber lighting).
  * Dedicated PWM outputs for solid-state relay (SSR) heater control and motor drive, plus hardware limit switch inputs.

---

## System Architecture

```mermaid
graph LR
    subgraph Power ["Power Subsystem"]
        PWR_IN["12V DC Input"] --> DCDC_5V["AP63205WU-7 (DC-DC 5V, 2A)"]
        PWR_IN --> DCDC_3V3["TPS54302DDCR (DC-DC 3.3V, 3A)"]
    end

    subgraph Sensors ["Analog & Sensor Front-End"]
        PT100["RTD Sensor PT100"] --> MAX31865["MAX31865 (SPI)"]
        TC["K-Type Thermocouple"] --> MAX6675["MAX6675 (SPI)"]
    end

    subgraph Core ["Compute Core & Debug"]
        direction TB
        subgraph STM_Block ["STM32 + Debug"]
            STLINK["ST-Link (SWD)"] --> STM32["STM32 MCU"]
            STM32 <-->|"SPI"| FLASH["SPI Flash"]
        end
        subgraph ESP_Block ["ESP32 + Flashing"]
            USBC["USB Type-C (Prog)"] -->|"USB/UART"| ESP32["ESP32 (Wi-Fi / BLE)"]
        end
        STM32 <-->|"SPI / UART"| ESP32
    end

    subgraph Interfaces ["External Interfaces"]
        USBA["USB Type-A (Host)"] <-->|"USB OTG"| STM32
        MAX3485["MAX3485 (RS-485)"] <-->|"UART"| STM32
        LCD["HMI Screen"] <-->|"UART"| STM32
    end

    subgraph Actuators ["Power & Actuators"]
        ULN2803["ULN2803 Drivers"] --> RELAYS["Relays (Fans, Lamp)"]
        STM32 -->|"GPIO / PWM"| ULN2803
        STM32 -->|"PWM"| HEATER["Heater Control / Motor"]
    end

    MAX31865 -->|"SPI"| STM32
    MAX6675 -->|"SPI"| STM32
```

---

## PCB Design & Layout Highlights

* **Design for Manufacturing (DFM):** Engineered for **single-sided component assembly** (all SMD/THT components placed on the Top layer) to minimize stencil, silkscreen, and PCBA contract manufacturing costs.
* **Ground Plane Partitioning & EMC:** Distinct separation between the high-voltage relay switching zone and sensitive low-level analog/digital ground planes on the Bottom layer, reinforced with perimeter via stitching.
* **Functional Zoning:** Clear physical segregation of noisy switching power supplies (left), sensitive analog front-end (`MAX6675` / `MAX31865`, bottom-left), RF/MCU section (bottom-right), and high-current relay outputs (top-right).
* **Serviceability:** Dedicated, easily accessible debug and programming headers (`SWD` for STM32 and `USB Type-C` for ESP32) for rapid lab bring-up and production flashing.

---

## Hardware Renders

| Top View (Component Placement & Zoning) | Bottom View (Ground Partitioning & Routing) |
| :---: | :---: |
| ![Top 3D Render](docs/top_3d.png) | ![Bottom 3D Render](docs/bottom_3d.png) |

---

## Repository Structure

```text
├── docs/               # 3D renders, block diagrams, and layout screenshots
├── firmware-drivers/   # Sanitized peripheral drivers (SPI sensors, RS-485 parser, FSM)
└── README.md           # System architecture and hardware design overview
```

> *Note: Full manufacturing files (Gerbers, BOM, native CAD schematics) are omitted due to commercial IP restrictions. Selected sanitized peripheral drivers and layout snapshots are provided to demonstrate hardware/firmware architecture.*
