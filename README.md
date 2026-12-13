# Dual-MCU Industrial Thermal & Process Controller

A custom-designed industrial controller PCB built around a **dual-MCU architecture (STM32 + ESP32)** for high-temperature thermal equipment, process automation, and remote telemetry. 

The board handles precision temperature acquisition across wide thermal ranges, isolated industrial communications, local HMI control, and high-power actuator switching.

<img width="500" alt="PCB-FRONT_1" src="https://github.com/user-attachments/assets/f52f46f3-9baf-4bd2-a2b8-4465ba53dffb" />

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
  * Dedicated PWM output for solid-state relay (SSR) heater control and motor drive, plus hardware limit switch inputs.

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

| Top View (3D Render) | Bottom View (Ground Partitioning) |
| :---: | :---: |
| <img width="100%" alt="PCB-FRONT" src="https://github.com/user-attachments/assets/59d564f5-720b-4dc8-b591-7a11342b1be2" /> | <img width="100%" alt="PCB-BOTTOM" src="https://github.com/user-attachments/assets/8665a6ad-d0ce-4443-83e7-c8fd713c5a65" /> | 

## PCB Layout & EMC Details

### 1. Step-Down Buck Converters (5V AP63205 & 3.3V TPS54302)
*Minimized high-frequency switching loops, wide copper pours for thermal dissipation, dense ceramic decoupling, and via stitching to the ground plane.*

| 3.3V Buck Converter (2D Copper) | 3.3V Buck Converter (3D View) |
| :---: | :---: |
| <img width=55%" alt="3.3V 2D" src="https://github.com/user-attachments/assets/30f6659b-d0d5-4140-9b9a-a6256956bffb" /> | <img width="65%" alt="3.3V 3D" src="https://github.com/user-attachments/assets/6514f0ce-8f4c-45cb-8e3c-f5344e330494" /> |

| 5V Buck Converter (2D Copper) | 5V Buck Converter (3D View) |
| :---: | :---: |
| <img width="55%" alt="5V 2D" src="https://github.com/user-attachments/assets/893bbadf-b606-4066-bb46-c0730cff6e6c" /> | <img width="65%" alt="5V 3D" src="https://github.com/user-attachments/assets/c38bd899-e380-4270-b486-e5fac4b596c9" /> |


### 2. High-Speed & Industrial Interfaces (USB Type-C & RS-485)
*90Ω impedance-controlled differential pair routing with length matching, inline TVS ESD protection placed directly at the connectors, and switchable 120Ω termination.*

| USB Type-C (90Ω Differential Pair) | RS-485 with SM712 Surge Protection |
| :---: | :---: |
| <img width="100%" alt="USB 2D" src="ВСТАВИТЬ_ССЫЛКУ_USB_2D" /> | <img width="100%" alt="RS485 2D" src="ВСТАВИТЬ_ССЫЛКУ_RS485_2D" /> |


---

## Repository Structure

```text
└── README.md           # System architecture and hardware design overview
```

> *Note: Full manufacturing files (Gerbers, BOM, native CAD schematics) are omitted due to commercial IP restrictions. Selected sanitized peripheral drivers and layout snapshots are provided to demonstrate hardware/firmware architecture.*
