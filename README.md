# STM32F407 IoT Gateway — 4-Layer PCB

**IoT gateway board based on the STM32F407VGTx, designed in KiCad 10: Ethernet, Wi-Fi, isolated RS485, four relay outputs, SPI flash and an onboard USB-C debug probe.**

![MCU](https://img.shields.io/badge/MCU-STM32F407VGTx-1664a3?style=flat-square)
![KiCad](https://img.shields.io/badge/Designed%20with-KiCad%2010-3156a3?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-4%20copper%20layers-147d64?style=flat-square)
![ERC and DRC](https://img.shields.io/badge/ERC%20%26%20DRC-0%20errors-2e7d32?style=flat-square)
![Hardware](https://img.shields.io/badge/Hardware-prototype%20pending-e7a12f?style=flat-square)

![STM32F407 IoT Gateway, 3D view of the top side](images/IoT_gateway_STM32F407.png)

> [!IMPORTANT]
> **Status:** the schematic, PCB and production files are complete. ERC and DRC in KiCad 10.0.6 both report 0 errors. The board **has not been fabricated, assembled or tested yet**, and the repository has no application firmware for the STM32F407 or the ESP32-C3. The remaining work is listed in [section 9](#9-project-status).

**Quick downloads:** [Schematic PDF](schematic.pdf) · [Gerber + drill](production/STM32F407_IoT_Gateway_1.0.zip) · [BOM](production/bom.csv) · [Component positions](production/positions.csv) · [KiCad library](lib/)

**Contents:** [1. Specifications](#1-specifications) · [2. Architecture](#2-system-architecture) · [3. Connectors](#3-connectors--pinout) · [4. STM32F407 pins](#4-stm32f407-pin-map) · [5. Power](#5-power) · [6. PCB](#6-pcb) · [7. Programming](#7-programming--debugging) · [8. Files](#8-project-files) · [9. Status](#9-project-status) · [10. Safety](#10-safety) · [11. License](#11-license)

## 1. Specifications

| Item | Specification |
| --- | --- |
| Main MCU | **STM32F407VGTx** (U3): 168 MHz Cortex-M4F, 1 MB flash, 192 KB SRAM |
| Ethernet | 10/100 Mbps, **LAN8720A** PHY (U6) over RMII, RJ45 jack with integrated magnetics (J14) |
| Wi-Fi, Bluetooth LE | **ESP32-C3-WROOM-02U** (U14), 2.4 GHz, needs an external antenna connected to the module |
| RS485 | **ADM2861E** (U10), isolated signal and power, half-duplex, up to 500 kbps |
| Relays | 4 SPDT channels (K1–K4), 12 V coils, driven by a **ULN2003A** (U11), one indicator LED per channel |
| External flash | **W25Q128JVS** (U4), 16 MB SPI NOR |
| Sensors | **TMP1075** (U12) for board temperature, **INA226** (U13) for voltage and current on the 12 V rail |
| RTC | 32.768 kHz crystal, CR2032 backup battery |
| GPIO | 46 pins of U3 on three 2×10 headers, 3.3 V logic |
| Programming and debug | **STM32F103CBTx** debug section (U1) on USB-C, plus a separate programming header for each microcontroller |
| Power input | 12 VDC jack with a 2 A fuse, a reverse-polarity protection diode and a TVS diode for surges |
| PCB | 146 × 102 mm, 4 layers, 1.6 mm thick, all components on the top side |

## 2. System Architecture

```mermaid
flowchart LR
    PC["Computer"] -->|"USB-C J2"| U1["U1 STM32F103CBTx<br/>debug section"]
    U1 <-->|"SWD, UART"| U3["U3 STM32F407VGTx<br/>main MCU"]
    U3 <-->|"RMII"| U6["U6 LAN8720A"]
    U6 --- J14["RJ45 J14"]
    U3 <-->|"UART4"| U10["U10 ADM2861E<br/>isolated"]
    U10 --- J5["RS485 J5"]
    U3 -->|"4 GPIO"| U11["U11 ULN2003A"]
    U11 --> K["Relays K1–K4<br/>terminals J6–J9"]
    U3 <-->|"USART2, JP1, JP2"| U14["U14 ESP32-C3"]
    U14 --- ANT["External antenna"]
    U3 <-->|"SPI2"| U4["U4 W25Q128<br/>16 MB flash"]
    U3 <-->|"I2C1"| S["U12 TMP1075<br/>U13 INA226"]
    U3 --- G["46 GPIO<br/>J4, J11, J12"]
```

## 3. Connectors & Pinout

All connectors are on the board edges. The header pin names are printed on both sides of the board.

| Connector | Edge | Used for | Pin order |
| --- | --- | --- | --- |
| **J10** | Left | 12 VDC power input | Center positive |
| **J14** | Left | Ethernet | RJ45 |
| **J13** | Left | Programming the ESP32-C3 over UART0 | 1 `3V3` · 2 `GND` · 3 `RX` · 4 `TX` · 5 `BOOT` |
| **J4** | Top | GPIO, ports B, C, D | See the table below |
| **J15** | Top | SWD of **U3**, labeled `SWD F407` | 1 `3V3` · 2 `DIO` · 3 `GND` · 4 `CLK` · 5 `RST` |
| **J1** | Top | SWD of **U1**, labeled `SWD F103` | 1 `3V3` · 2 `DIO` · 3 `GND` · 4 `CLK` · 5 `RST` |
| **J2** | Right | USB-C, connected to U1 | USB 2.0 |
| **J5** | Right | RS485 | 1 `A` · 2 `B` · 3 `GND` on the bus side |
| **J6–J9** | Bottom | Contacts of relays 1–4 | 1 `NO` · 2 `COM` · 3 `NC` |
| **J11** | Bottom | GPIO, ports D, E | See the table below |
| **J12** | Bottom | GPIO, ports A, B | See the table below |

### GPIO Headers

The three tables show the pins where they are on the board, seen from the component side. Pin 1 is in the bottom left corner.

**J4**

| Even pins | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Top row** | PB14 | PC7 | PC13 | PD3 | PD12 | PB15 | PC8 | PD0 | PD4 | GND |
| **Bottom row** | 3V3 | PC0 | PC9 | PD1 | PD7 | GND | PC6 | PC12 | PD2 | GND |
| Odd pins | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 |

**J11**

| Even pins | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Top row** | PD13 | PE1 | PE6 | PE14 | GND | PD14 | PE3 | PE7 | PE15 | GND |
| **Bottom row** | 3V3 | PD15 | PE4 | PE12 | GND | GND | PE0 | PE5 | PE13 | 3V3 |
| Odd pins | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 |

**J12**

| Even pins | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Top row** | PA0 | PA6 | PA11 | PB1 | GND | PA3 | PA8 | PA12 | PB2 | 3V3 |
| **Bottom row** | 3V3 | PA4 | PA9 | PA15 | PB4 | GND | PA5 | PA10 | PB0 | PB5 |
| Odd pins | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 |

### Buttons, Jumpers and LEDs

| Reference | Function |
| --- | --- |
| **SW1** `RESET` | Resets U3 |
| **S1** `ESP BOOT`, **S2** `ESP RESET` | Put the ESP32-C3 into download mode |
| **SW2** `VTREF` | Connects the 3.3 V supply of U3 to the target voltage input of U1 (pin PA0) |
| **JP1**, **JP2** | Close to connect the UART between U3 and the ESP32-C3 |
| **JP3-120R1** | Close to connect the 120 Ω RS485 termination resistor |
| **JP4-bias1**, **JP4-bias2** | Close both to bias the RS485 bus: B to the bus GND and A to the isolated 3.3 V, 330 Ω each |
| **D12** green, **D13** red | 12 V power present, USB-C power present |
| **D1** red, **D2** blue | Status of U1 |
| **D8–D11** | Relays 1–4 are on |
| **BT1** | CR2032 battery for the RTC, positive side up. It is the only supply for VBAT of U3, so it must be installed |

## 4. STM32F407 Pin Map

### Pins Used on the Board

| Block | U3 pins | Notes for firmware |
| --- | --- | --- |
| Clock | PH0, PH1 · PC14, PC15 | 8 MHz HSE (Y4) · 32.768 kHz LSE (Y3) |
| Ethernet RMII | PA1 `REF_CLK` · PA2 `MDIO` · PC1 `MDC` · PA7 `CRS_DV` · PC4 `RXD0` · PC5 `RXD1` · PB11 `TX_EN` · PB12 `TXD0` · PB13 `TXD1` | The PHY address is 0. The LAN8720A supplies the 50 MHz clock for `REF_CLK` |
| LAN8720A reset | PE2 | Active low. Hold it low for at least 100 µs and do not release it earlier than 25 ms after power is up |
| ESP32-C3 | PD5 `TX` · PD6 `RX` | USART2. On the ESP32-C3 side: IO6 `RX`, IO7 `TX` |
| RS485 | PC10 `TX` · PC11 `RX` · PD10 `DIR` | UART4. `DIR` high transmits, `DIR` low receives |
| Virtual COM port | PD8 `TX` · PD9 `RX` | USART3, through U1 to USB-C |
| Relays 1, 2, 3, 4 | PE8 · PE9 · PE10 · PE11 | High turns the relay on. Pull-down resistors keep the relays off while U3 is in reset |
| W25Q128 flash | PB10 `SCK` · PC2 `MISO` · PC3 `MOSI` · PB9 `CS` | SPI2, `CS` is driven as a GPIO |
| TMP1075, INA226 | PB6 `SCL` · PB7 `SDA` | I2C1, 7-bit addresses `0x48` and `0x40` |
| Alert outputs | PB8 (TMP1075) · PD11 (INA226) | 10 kΩ pull-ups, active low |
| Debug | PA13 `SWDIO` · PA14 `SWCLK` · PB3 `SWO` | Shared by J15 and U1; `SWO` goes only to U1 |

BOOT0 is pulled down to GND, so U3 always boots from flash.

### Free Peripherals on the Headers

| Peripheral | Pins | Location |
| --- | --- | --- |
| USART1 | PA9 `TX` · PA10 `RX` | J12-5 · J12-15 |
| USART6 | PC6 `TX` · PC7 `RX` | J4-13 · J4-4 |
| CAN1 | PD0 `RX` · PD1 `TX` | J4-16 · J4-7 (needs an external transceiver) |
| SPI1 | PA5 `SCK` · PA6 `MISO` · PB5 `MOSI` · PA4 `NSS` | J12-13 · J12-4 · J12-19 · J12-3 |
| I2C3 | PA8 `SCL` · PC9 `SDA` | J12-14 · J4-5 |
| USB OTG FS | PA11 `DM` · PA12 `DP` | J12-6 · J12-16 |
| SDIO, 1-bit | PC8 `D0` · PC12 `CK` · PD2 `CMD` | J4-14 · J4-15 · J4-17 |
| DAC | PA4 · PA5 | J12-3 · J12-13 |
| ADC | PA0 · PA3 · PA4 · PA5 · PA6 · PB0 · PB1 · PC0 | J12-2 · J12-12 · J12-3 · J12-13 · J12-4 · J12-17 · J12-8 · J4-3 |
| TIM3 PWM | PC6 · PC7 · PC8 · PC9 | J4-13 · J4-4 · J4-14 · J4-5 |
| TIM4 PWM | PD12 · PD13 · PD14 · PD15 | J4-10 · J11-2 · J11-12 · J11-3 |

Each pin can have only one function at a time. For example, SPI1 and the DAC cannot be used together.

## 5. Power

| Rail | Generated from | Supplies |
| --- | --- | --- |
| `+12V_PROTECTED` | J10 → fuse F1 → reverse-polarity diode D5 → current-sense resistor R56 | Both buck converters, relay coils |
| `+3V3_SYS` | **AP63203** (U7), 3.3 V buck, IC rated for 2 A | U3, ESP32-C3, Ethernet, RS485, flash, sensors, headers |
| `+5V_BUCK` | **AP63205** (U8), 5 V buck, IC rated for 2 A | Debug section, through D3 |
| `+3V3_STLINK` | **AP2112K-3.3** (U9), fed from `+5V_BUCK` or USB-C | U1 |
| `RS485_VISO` | ADM2861E (U10), isolated 3.3 V | Bus side of the RS485 interface |

> [!WARNING]
> - Supply **12 VDC, never more than 15 V**. The TVS diode D6 (SMBJ15CA) can only withstand up to 15 V continuously.
> - **USB-C powers only U1.** U3, the ESP32-C3 and Ethernet run only from the 12 V input.

The INA226 measures the total current drawn from the 12 V input through R56 = 20 mΩ, with a range of ±4.096 A and a resolution of 0.125 mA.

## 6. PCB

| Parameter | Value |
| --- | --- |
| Size | 146 × 102 mm, 4 M3 mounting holes, 3 fiducials |
| Stackup | JLC04161H-3313A |
| Routing style | X-Y: horizontal on the top layer, vertical on the bottom layer; traces to the headers run as parallel buses |
| Track width, clearance | 0.2 mm and 0.18 mm minimum (0.15 mm only between the pins of U5) |
| Vias | 0.6 mm with a 0.3 mm drill |
| Ethernet TX and RX pairs | 100 Ω differential: 0.2187 mm wide, 0.2 mm gap, no layer change |
| USB D+, D− pair | 90 Ω differential (91–93 Ω calculated): 0.28 mm wide, 0.22 mm gap, no layer change |
| RS485 area | At least 7.4 mm from the logic side on all 4 layers, with its own bus GND |
| Relay contacts | At least 3.2 mm from the control circuit, with slots on both sides of the COM pins |

| Perspective view | Bottom side |
| :---: | :---: |
| ![3D perspective view](images/IoT_gateway_STM32F407%281%29.png) | ![3D view of the bottom side](images/IoT_gateway_STM32F407%282%29.png) |

| `F.Cu`: components, horizontal signals | `In1.Cu`: GND |
| :---: | :---: |
| ![F.Cu layer](images/F_cu.png) | ![In1.Cu layer](images/In1_cu.png) |

| `In2.Cu`: 3.3 V power | `B.Cu`: vertical signals |
| :---: | :---: |
| ![In2.Cu layer](images/In2_cu.png) | ![B.Cu layer](images/B_cu.png) |

| All four layers | Component placement |
| :---: | :---: |
| ![All four copper layers](images/F_in1_in2_B.png) | ![Component placement](images/footprint.png) |

The images are rendered from the KiCad files. They are not photos of a real board. The 3D model of the RJ45 jack is a simplified shape that only shows its position.

## 7. Programming & Debugging

The board has three microcontrollers, each with its own programming header:

| Header | Programs | Tool |
| --- | --- | --- |
| **J15** | U3, STM32F407 (main application) | ST-Link or another SWD probe |
| **J1** | U1, STM32F103 (debug section) | ST-Link or another SWD probe |
| **J13** | U14, ESP32-C3 (Wi-Fi) | USB-to-UART adapter with 3.3 V logic |

> [!CAUTION]
> J15 and J1 have the same pin order. Read the `SWD F407` or `SWD F103` label on the board before you plug in a probe. Power the board from the 12 V jack, not through the `3V3` pin of the programmer.

**First power-up:** use a 12 V supply with a current limit, then measure pin 1 of J15 and pin 1 of J1. Both must read about 3.3 V before you flash any firmware.

### U3 via J15

```bash
# STM32CubeProgrammer
STM32_Programmer_CLI -c port=SWD -w firmware.bin 0x08000000 -v -rst

# or OpenOCD
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg -c "program firmware.elf verify reset exit"
```

### ESP32-C3 via J13

1. Connect `RX` of J13 to `TX` of the adapter, `TX` to `RX`, and connect the `GND` pins together.
2. Hold **ESP BOOT**, press and release **ESP RESET**, then release **ESP BOOT**.
3. Flash with ESP-IDF:

```bash
idf.py set-target esp32c3
idf.py -p COM5 flash monitor    # replace COM5 with the port of your adapter
```

Press **ESP RESET** to run the new firmware.

### U3 via USB-C

USB-C can program U3 only after U1 has its own firmware. The repository includes the source code of [dap42](https://github.com/devanlai/dap42), an open-source CMSIS-DAP firmware, in [`firrmware_STLINKV2/`](firrmware_STLINKV2/). Its `STLINKV2-1` configuration uses the same pins as U1:

| Function | Pins in dap42 | U1 on this board |
| --- | --- | --- |
| SWDIO, SWCLK, reset | PB14, PB13, PB0 | PB14, PB13, PB0 → PA13, PA14, NRST of U3 |
| Virtual COM port | PA2 `TX`, PA3 `RX` | PA2 → PD9, PA3 ← PD8 of U3 |
| USB D+ pull-up enable | PA15 | PA15, through Q1 |
| LED | PA9 | PA9 (D1, D2) |
| Crystal | 8 MHz | Y1, 8 MHz |
| SWO | Not supported yet | PA10 ← PB3 of U3 |

**Build** on Ubuntu or WSL:

```bash
sudo apt install git make python3 gcc-arm-none-eabi libnewlib-arm-none-eabi
cd firrmware_STLINKV2
git clone https://github.com/libopencm3/libopencm3.git libopencm3
git -C libopencm3 checkout 3a85f91ed8bfe3322cda4ccec63eae2717f67f00
make DAP103-NUCLEO.bin
```

**Flash U1** through J1:

```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c "program build/DAP103-NUCLEO.bin verify reset exit 0x08000000"
```

**Flash U3** over USB-C, with 12 V connected to the board:

```bash
openocd -f interface/cmsis-dap.cfg -f target/stm32f4x.cfg -c "program firmware.elf verify reset exit"
```

> [!NOTE]
> This firmware builds successfully and its pins have been checked against the schematic, but it **has not been run on a real board yet**. dap42 is not the ST-LINK firmware from ST: use it with OpenOCD or pyOCD, because STM32CubeProgrammer does not recognize it.

## 8. Project Files

```text
IoT_Gateway_STM32F407VGTx/
├── IoT_gateway_STM32F407.kicad_pro     # open this file first
├── IoT_gateway_STM32F407.kicad_sch     # schematic, root sheet
├── STLINK_V2.kicad_sch                 # debug section sheet: U1 and USB-C
├── Ethernet.kicad_sch                  # Ethernet sheet
├── IoT_gateway_STM32F407.kicad_pcb     # 4-layer PCB
├── IoT_gateway_STM32F407.kicad_dru     # clearance rules for RS485, relays, RJ45
├── sym-lib-table, fp-lib-table         # library tables, point to lib/
├── lib/                                # symbols, footprints, 3D models
├── schematic.pdf                       # schematic, 3 pages
├── images/                             # 3D renders and layer images
├── production/                         # Gerber, drill, BOM, positions, netlist
└── firrmware_STLINKV2/                 # dap42 source code for U1
```

### Opening the Project

1. Install **KiCad 10** or later. Older versions cannot open these files.
2. Download the repository, or run `git clone https://github.com/minhtenlado/IoT_Gateway_STM32F407VGTx.git`.
3. Open `IoT_gateway_STM32F407.kicad_pro`.

No extra libraries are needed: the symbols, footprints and 3D models are all in [`lib/`](lib/). When you copy the project, keep `lib/` next to the `.kicad_pro` file.

### Ordering the Board

Upload `production/STM32F407_IoT_Gateway_1.0.zip` to the order page of the PCB manufacturer. Select 4 layers, 1.6 mm thickness and the JLC04161H-3313A stackup. JLCPCB lists this stackup as "Special", so check the price first. If you also order assembly, note that `bom.csv` has LCSC part numbers only for Y1 and Y4.

## 9. Project Status

**Done**

- [x] 3-sheet schematic, ERC with 0 errors and 0 warnings.
- [x] 4-layer PCB, DRC with 0 errors and 0 unconnected items, matches the schematic. 4 warnings are left on purpose, because the silkscreen outlines of J10 and J2 extend past the board edge.
- [x] All libraries are inside the project, which opens on a computer without the KiCad libraries installed.
- [x] Gerber, drill, BOM and component position files.
- [x] dap42 firmware for U1 builds successfully.

**Before ordering boards**

- [ ] Compare the J14 footprint with a real HR911105A RJ45 jack.
- [ ] Choose order codes for Y2 (25 MHz, CL 10–12 pF) and Y3 (32.768 kHz, CL 7 pF).
- [ ] Fill in the missing order codes in `bom.csv`.
- [ ] Decide whether to add a TVS diode for the RS485 port, snubbers for the relay contacts and a VBAT supply path from 3.3 V.

**After assembling a prototype**

- [ ] Measure the supply rails, the current consumption and the temperature of U7 and U8.
- [ ] Program all three microcontrollers and debug U3 over USB-C.
- [ ] Test Ethernet, Wi-Fi, RS485, relays, flash, sensors and the RTC.
- [ ] Write the application firmware for the STM32F407 and the ESP32-C3.

## 10. Safety

> [!WARNING]
> **Do not connect mains voltage to J6–J9 until the design has been verified for it.** The COM pin and the coil pins of each relay are only 3.2 mm apart, a distance set by the relay pinout. The SANYOU SRD datasheet gives a dielectric strength of 1500 VAC for 1 minute between coil and contacts. The board also has no fuse and no snubber on the contact side.

- **RS485:** the ADM2861E is rated for 5.7 kV rms isolation, but the copper clearance on the board is 7.4 mm. The isolation of the whole board must be assessed against the standard that applies.
- **GPIO, UART, SWD:** 3.3 V logic. Do not connect 5 V signals directly to the headers.
- The production files are design documents, not a safety certification.

## 11. License

- **Hardware:** the repository has no `LICENSE` file yet, so being public does not mean permission to copy, modify or sell the design.
- **Third-party libraries and 3D models:** they keep their own licenses, see [`lib/README.md`](lib/README.md).
- **dap42:** ISC license, with some parts under Apache-2.0 and LGPLv3, see [`firrmware_STLINKV2/LICENSE`](firrmware_STLINKV2/LICENSE).

---

**Designed by Phan Huynh Van Do** · **HW Rev 1.0** · **2026**
