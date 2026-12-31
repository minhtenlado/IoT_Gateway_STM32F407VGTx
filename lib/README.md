# KiCad Library for the STM32F407 IoT Gateway

This folder contains every symbol, footprint and 3D model used by the schematic and the PCB. `sym-lib-table` and `fp-lib-table` in the project root point here with `${KIPRJMOD}`, so the project opens on another computer without installing any extra library. For the board itself, see the [main README](../README.md).

| Path | Contents |
| --- | --- |
| `symbols/IoT_gateway_STM32F407.kicad_sym` | 43 symbols |
| `footprints/IoT_gateway_STM32F407.pretty/` | 50 footprints |
| `3dmodels/` | 47 STEP models |

## Main Components

| On the board | Symbol | Footprint |
| --- | --- | --- |
| U1 | `STM32F103CBTx` | `LQFP-48_7x7mm_P0.5mm` |
| U3 | `STM32F407VGTx` | `LQFP-100_14x14mm_P0.5mm` |
| U4 | `W25Q128JVS` | `SOIC-8_5.3x5.3mm_P1.27mm` |
| U5 | `TPD2E2U06DRL` | `SOT-553` |
| U6 | `LAN8720A` | `VQFN-24-1EP_4x4mm_P0.5mm_EP2.5x2.5mm_ThermalVias` |
| U7 | `AP63203WU` | `TSOT-23-6` |
| U8 | `AP63205WU` | `TSOT-23-6` |
| U9 | `AP2112K-3.3` | `SOT-23-5` |
| U10 | `ADM2861EBRNZ` | `RN-28-1_ADI-L` |
| U11 | `ULN2003A` | `SOIC-16_3.9x9.9mm_P1.27mm` |
| U12 | `TMP1075D` | `SO-8_3.9x4.9mm_P1.27mm` |
| U13 | `INA226` | `TSSOP-10_3x3mm_P0.5mm` |
| U14 | `ESP32-C3-WROOM-02U` | `ESP32-C3-WROOM-02U` |
| Q1 | `BC849` | `SOT-23` |
| Y1, Y4 | `Crystal` | `Crystal_SMD_HC49-SD` |
| Y2 | `Crystal_GND24` | `Crystal_SMD_3225-4Pin_3.2x2.5mm` |
| Y3 | `Crystal` | `Crystal_SMD_3215-2Pin_3.2x1.5mm` |
| L1, L2 | `L` | `L_Bourns_SRN6045TA` |
| K1–K4 | `SANYOU_SRD_Form_C` | `Relay_SPDT_SANYOU_SRD_Series_Form_C` |
| J1, J13, J15 | `Conn_01x05_Pin` | `PinHeader_1x05_P2.54mm_Vertical` |
| J2 | `USB_C_Receptacle_USB2.0_16P` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` |
| J4, J11, J12 | `Conn_02x10_Top_Bottom` | `PinHeader_2x10_P2.54mm_Vertical` |
| J5 | `Screw_Terminal_01x03` | `TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal` |
| J6–J9 | `Screw_Terminal_01x03` | `TerminalBlock_Phoenix_MKDS-3-3-5.08_1x03_P5.08mm_Horizontal` |
| J10 | `Barrel_Jack_Switch` | `BarrelJack_CUI_PJ-102AH_Horizontal` |
| J14 | `RJ45_Hanrun_HR911105A_Horizontal` | `RJ45_Hanrun_HR911105A_Horizontal` |
| JP1, JP2, JP3-120R1, JP4-bias1, JP4-bias2 | `Jumper_2_Open` | `PinHeader_1x02_P2.54mm_Vertical` |
| S1, S2 | `TS-1187A-B-A-B` | `SW_TS-1187A-B-A-B` |
| SW1 | `SW_Push` | `SW_PUSH-12mm` |
| SW2 | `SW_SPDT` | `SW_Slide_SPDT_Straight_CK_OS102011MS2Q` |
| BT1 | `Battery_Cell` | `BatteryHolder_Keystone_3034_1x20mm` |

Resistors, capacitors, diodes, LEDs, the fuse and ferrite beads use generic symbols (`R`, `C`, `D`, `LED`...) with standard footprints for their size.

Each 3D file has the same name as its footprint, with five exceptions:

| Footprint | 3D file |
| --- | --- |
| `BarrelJack_CUI_PJ-102AH_Horizontal` | `BarrelJack_Horizontal.step` |
| `RJ45_Hanrun_HR911105A_Horizontal` | `RJ45_HR911105A.step` |
| `RN-28-1_ADI-L` | `RN-28-1_ADI.step` |
| `SW_PUSH-12mm` | `SW_PUSH-12mm_Wuerth-430476085716.step` |
| `VQFN-24-1EP_4x4mm_P0.5mm_EP2.5x2.5mm_ThermalVias` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm.step` |

Mounting holes, fiducials and test points have no 3D model because they are not components.

## Using the Library in Another Project

1. Copy the `lib/` folder next to the `.kicad_pro` file of that project.
2. Open **Preferences > Manage Symbol Libraries**, go to the **Project Specific Libraries** tab and add `${KIPRJMOD}/lib/symbols/IoT_gateway_STM32F407.kicad_sym`.
3. Open **Preferences > Manage Footprint Libraries**, go to the same tab and add `${KIPRJMOD}/lib/footprints/IoT_gateway_STM32F407.pretty`.
4. Set the nickname of both to `IoT_gateway_STM32F407`, because the symbols use this name to find their footprints.

Do not rename the `lib/` folder, because the 3D paths in the footprints are `${KIPRJMOD}/lib/3dmodels/`. Generic symbols such as `R`, `C`, `LED` and the connectors have no footprint assigned, so choose one from the table above. For `ADM2861EBRNZ` you also have to assign the `RN-28-1_ADI-L` footprint yourself.

## Differences from the Original Libraries

- The thermal vias of the ESP32-C3-WROOM-02U (12 vias) and the LAN8720A (9 vias) use 0.3 mm holes instead of 0.2 mm.
- The ADM2861E footprint no longer has the `*` mark that was printed twice at pin 1.
- SW1 and J10 use similar 3D models from the KiCad library, because KiCad has no exact model for these two footprints.
- The footprint filters of the connectors, screw terminals and LEDs have no library name in them, so they match the single library used here.

## Sources and Licenses

| Item | Source | License |
| --- | --- | --- |
| ADM2861E symbol, footprint, STEP | Ultra Librarian | Terms of Ultra Librarian |
| TS-1187A-B-A-B symbol, footprint | SnapEDA | Terms of SnapEDA |
| `USB_C_Receptacle_HRO_TYPE-C-31-M-12.step` | [ebastler/marbastlib](https://github.com/ebastler/marbastlib), original file `CON_TYPE-C-31-M-12.step`, only renamed | [CERN-OHL-P v2](https://github.com/ebastler/marbastlib/blob/main/LICENSE) |
| `SW_TS-1187A-B-A-B.step` | [MaloufSleep/ME-ESP8266](https://github.com/MaloufSleep/ME-ESP8266), original file `TS-1187A-B-A-B.step`, only renamed | MIT, text below |
| `RJ45_HR911105A.step` | Simplified shape drawn from the dimensions of the KiCad footprint, 13.4 mm high. It only shows the position; do not use it to check the fit of an enclosure | Part of this project |
| Everything else | Standard KiCad 10 libraries | CC-BY-SA 4.0 with the [exception for electronic designs](https://www.kicad.org/libraries/license/) |

### MIT License (SW_TS-1187A-B-A-B.step)

Copyright (c) 2020 Malouf

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
