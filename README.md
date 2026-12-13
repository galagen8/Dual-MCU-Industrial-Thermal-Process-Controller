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
flowchart TD
    subgraph Power ["Power Subsystem"]
        direction LR
        VIN["12V DC Input"] --> DCDC5["AP63205WU-7 (5V/2A)"]
        VIN --> DCDC3["TPS54302DDCR (3.3V/3A)"]
    end

    subgraph Sensors ["Analog & Sensor Front-End"]
        direction LR
        PT100["RTD Sensor PT100"] --> MAX31["MAX31865 (SPI)"]
        TC["K-Type Thermocouple"] --> MAX66["MAX6675 (SPI)"]
    end

    subgraph Interfaces ["External Interfaces"]
        direction LR
        HMI["HMI Touch Screen"]
        USBH["USB Type-A Host"]
        RS485["MAX3485 (RS-485)"]
    end

    subgraph Core ["Compute Core & Debug"]
        direction TB
        subgraph STM_Group ["STM32 & Debug"]
            direction LR
            STLINK["ST-Link (SWD)"] -.-> STM["STM32F405 MCU"]
            STM <-->|SPI| FLASH["W25Q128 SPI Flash"]
        end

        subgraph ESP_Group ["ESP32 & Flashing"]
            direction LR
            USBC["USB Type-C (Prog)"] -.->|USB/UART| ESP["ESP32-S3 (Wi-Fi / BLE)"]
        end

        STM <-->|SPI / UART| ESP
    end

    subgraph Actuators ["Power & Actuators"]
        direction LR
        ULN["ULN2803 Driver"] --> REL["Relays (Fans, Lamp)"]
        SSR["Heater Control (SSR)"]
    end

    %% Main Connections
    MAX31 & MAX66 -->|SPI| STM
    HMI <-->|UART| STM
    USBH <-->|USB OTG| STM
    RS485 <-->|UART| STM

    STM -->|GPIO / PWM| ULN
    STM -->|PWM| SSR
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
| <img width="55%" alt="3.3V 2D" src="https://github.com/user-attachments/assets/2052230c-d5a2-42ba-b95b-337c12cdb0d5" /> | <img width="65%" alt="3.3V 3D" src="https://github.com/user-attachments/assets/6514f0ce-8f4c-45cb-8e3c-f5344e330494" /> |

| 5V Buck Converter (2D Copper) | 5V Buck Converter (3D View) |
| :---: | :---: |
| <img width="55%" alt="5V 2D" src="https://github.com/user-attachments/assets/893bbadf-b606-4066-bb46-c0730cff6e6c" /> | <img width="65%" alt="5V 3D" src="https://github.com/user-attachments/assets/c38bd899-e380-4270-b486-e5fac4b596c9" /> |


### 2. High-Speed & Industrial Interfaces (USB Type-C & RS-485)


| RS-485 with SM712 Surge Protection | Screen ESD Protection (D9) |
| :---: | :---: |
| <img width="75%" alt="ESD 2D" src="https://github.com/user-attachments/assets/b3c68847-6929-42a0-8f32-d1a52016743c" /> | <img width="55%" alt="RS485 2D" src="https://github.com/user-attachments/assets/5a009608-65a8-4cc8-9ab6-cb0dde02021a" /> |



---

## Repository Structure

```text
└── README.md           # System architecture and hardware design overview
```

> *Note: Full manufacturing files (Gerbers, BOM, native CAD schematics) are omitted due to commercial IP restrictions. Selected sanitized peripheral drivers and layout snapshots are provided to demonstrate hardware/firmware architecture.*
