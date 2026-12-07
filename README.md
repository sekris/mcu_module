# STM32F103C8T6 Development Board

A custom-designed STM32 microcontroller development board based on the **STM32F103C8T6 ARM Cortex-M3**. Designed in KiCad, featuring USB-C connectivity, SWD debugging, multiple communication interfaces, external oscillators, and GPIO expansion.

The board is intended for embedded systems development, electronics experimentation, and learning STM32 microcontroller programming.

### Schematic

![Schematic](images/schematic.png)

### PCB Layout

| PCB Front | PCB Back |
|---|---|
| ![PCB Front](images/pcb_front.png) | ![PCB Back](images/pcb_back.png) |

### 3D Visualization

![PCB 3D](images/pcb_2.png)

## Features

- STM32F103C8T6 ARM Cortex-M3 microcontroller
- 72 MHz maximum system clock
- USB-C connector with USB 2.0 Full-Speed connectivity
- 5V to 3.3V voltage regulation using AP2112K-3.3
- SWD programming and debugging interface
- External 8 MHz main oscillator
- External 32.768 kHz RTC oscillator
- SPI, I2C and two UART interfaces
- Four exposed ADC inputs
- 14-pin GPIO expansion header
- Programmable status LED
- Hardware reset and BOOT0 selection
- USB ESD protection
- Two-layer PCB with GND copper pours on both layers

## Future Improvements

- Adding text to pins on the PCB for easier use
- Rerouting clock crystals away from GPIO tracks
- Adding debug pads for easier testing
- Making the PCB more compact

## Hardware Specifications

| Specification | Description |
|---|---|
| Microcontroller | STM32F103C8T6 |
| Manufacturer | STMicroelectronics |
| CPU Architecture | ARM Cortex-M3 |
| Maximum CPU Frequency | 72 MHz |
| Flash Memory | 64 KB |
| SRAM | 20 KB |
| Package | LQFP-48 |
| Operating Logic Voltage | 3.3V |
| ADC Resolution | 12-bit |
| ADC Channels Exposed | 4 |
| Main Crystal | 8 MHz |
| RTC Crystal | 32.768 kHz |
| USB Interface | USB 2.0 Full-Speed |
| Voltage Regulator | AP2112K-3.3 |

## Power Supply

The board is powered through a USB-C connector providing a nominal 5V input.

The power supply circuit consists of:

- USB-C 5V input
- SK16 Schottky diode for input protection
- AP2112K-3.3 linear voltage regulator
- 100 nF and 10 µF input filtering capacitors
- 100 nF and 10 µF output filtering capacitors
- 5V and 3.3V power indicator LEDs

**Power specifications:**

| Parameter | Value |
|---|---|
| Input Voltage | 5V nominal |
| Regulated Output | 3.3V |
| Regulator | AP2112K-3.3 |
| Regulator Rated Output Current | Up to 600 mA, subject to thermal limitations |

## Communication Interfaces

The board exposes the STM32F103C8T6's communication peripherals through dedicated headers.

### USB 2.0 Full-Speed

| USB Signal | STM32 Pin |
|---|---|
| D- | PA11 |
| D+ | PA12 |
| VBUS | 5V |
| GND | GND |

Additional hardware:
- USB-C reversible connector
- USBLC6-2SC6 ESD protection
- 1.5 kΩ D+ pull-up resistor
- 5.1 kΩ CC1 and CC2 pull-down resistors

### I2C

Uses I2C1.

| Signal | STM32 Pin |
|---|---|
| SCL | PB6 |
| SDA | PB7 |

The I2C header provides 3.3V, GND, SCL and SDA.

### SPI

Uses SPI1.

| Signal | STM32 Pin |
|---|---|
| NSS / CS | PA4 |
| SCK | PA5 |
| MISO | PA6 |
| MOSI | PA7 |

The SPI header provides 3.3V, GND, SCK, MISO, MOSI and CS.

### UART

Two USART interfaces are exposed.

**USART1**

| Signal | STM32 Pin |
|---|---|
| TX | PA9 |
| RX | PA10 |

**USART2**

| Signal | STM32 Pin |
|---|---|
| TX | PA2 |
| RX | PA3 |

Both headers provide 3.3V, GND, TX and RX.

## Analog Inputs

Four ADC inputs are available through a dedicated header.

| ADC Channel | STM32 Pin |
|---|---|
| ADC1_IN0 | PA0 |
| ADC1_IN1 | PA1 |
| ADC1_IN8 | PB0 |
| ADC1_IN9 | PB1 |

The STM32 provides a 12-bit ADC peripheral.

**Note:** ADC input voltages must remain within the permitted analog input range. The board operates with a 3.3V analog supply.

## GPIO Expansion

A 14-pin GPIO header provides access to additional microcontroller pins for external modules, sensors, actuators and other peripherals.

The available GPIO assignments are documented in the KiCad schematic.

Some pins have alternative peripheral functions or special restrictions, so check the STM32F103C8T6 datasheet before assigning them.

## Programming and Debugging

### SWD

The board includes a dedicated 5-pin SWD header.

| Header Pin | Signal | STM32 Pin |
|---|---|---|
| 1 | 3.3V reference | 3.3V |
| 2 | GND | GND |
| 3 | SWDIO | PA13 |
| 4 | SWCLK | PA14 |
| 5 | NRST | NRST |

Compatible programmers and debuggers:
- ST-LINK V2
- ST-LINK V3

### USART Bootloader

The STM32F103C8T6 also supports firmware programming through its factory system bootloader using USART1.

| Signal | STM32 Pin |
|---|---|
| USART1 TX | PA9 |
| USART1 RX | PA10 |
| Boot selection | BOOT0 |

BOOT0 must be set HIGH before reset to enter the system bootloader.

**Note:** The factory ROM bootloader of the STM32F103C8T6 does not support USB DFU.

## Clock Configuration

The board uses two external crystals.

| Oscillator | Frequency | Purpose |
|---|---|---|
| Main Crystal | 8 MHz | Main system clock |
| RTC Crystal | 32.768 kHz | Real-time clock |

The STM32 PLL can generate a system clock of up to 72 MHz from the external main oscillator.

## Additional Hardware

| Component | Purpose |
|---|---|
| AP2112K-3.3 | 3.3V voltage regulation |
| USBLC6-2SC6 | USB data-line ESD protection |
| SK16 | Schottky diode |
| Status LED | Programmable MCU status indicator |
| Power LEDs | 5V and 3.3V power indication |
| Reset Button | Hardware reset |
| BOOT0 Circuit | Boot-mode selection |
| Decoupling Capacitors | Supply filtering and noise reduction |

## PCB Specifications

| Specification | Value |
|---|---|
| PCB Dimensions | 50.45 × 65.05 mm |
| Number of Layers | 2 |
| PCB Material | FR4 |
| Board Thickness | 1.6 mm |
| Copper | 1 oz (35 µm), if ordered with this specification |
| Surface Mount Components | Yes |
| Through-Hole Components | Yes |
| Ground Plane | Both layers |
| Mounting Holes | 4 |

## Development Environment

Recommended development tools:

- **KiCad** – Schematic and PCB design
- **STM32CubeIDE** – Firmware development
- **STM32CubeMX** – Peripheral configuration
- **STM32CubeProgrammer** – Firmware programming
- **ST-LINK** – Hardware debugging and programming

Firmware can be developed in C using the STM32 HAL or LL libraries, or through direct register programming.

## Testing and Validation

Initial power supply testing was performed using a FNIRSI 2C53T oscilloscope/multimeter.

| Test | Result |
|---|---|
| 3.3V regulator output | 3.302V measured |
| Power supply initial test | Passed |

Further validation is required for:
- USB communication
- SWD programming and debugging
- Oscillator startup and stability
- ADC measurements
- Communication interfaces
- Power supply behaviour under load
- Thermal performance

## Project Goals

This project was developed to gain practical experience in:

- Microcontroller hardware design
- Reading and interpreting datasheets
- Schematic design in KiCad
- PCB layout and routing
- Power supply design
- USB-C hardware implementation
- Signal integrity and grounding
- Embedded systems development

---

**Designed in KiCad. Built around the STM32F103C8T6.**
