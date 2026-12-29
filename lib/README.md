# Thư viện KiCad của STM32F407 IoT Gateway

Thư mục này chứa toàn bộ symbol, footprint và mô hình 3D mà schematic và PCB đang dùng. `sym-lib-table` và `fp-lib-table` ở thư mục gốc trỏ vào đây bằng `${KIPRJMOD}`, nên mở project trên máy khác không cần cài thêm thư viện. Thông tin về bo nằm ở [README chính](../README.md).

| Đường dẫn | Nội dung |
| --- | --- |
| `symbols/IoT_gateway_STM32F407.kicad_sym` | 43 symbol |
| `footprints/IoT_gateway_STM32F407.pretty/` | 50 footprint |
| `3dmodels/` | 47 mô hình STEP |

## Linh kiện chính

| Trên bo | Symbol | Footprint |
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

Điện trở, tụ, diode, LED, cầu chì và ferrite dùng symbol chung (`R`, `C`, `D`, `LED`...) với footprint chuẩn theo kích thước.

File 3D trùng tên với footprint, trừ năm trường hợp:

| Footprint | File 3D |
| --- | --- |
| `BarrelJack_CUI_PJ-102AH_Horizontal` | `BarrelJack_Horizontal.step` |
| `RJ45_Hanrun_HR911105A_Horizontal` | `RJ45_HR911105A.step` |
| `RN-28-1_ADI-L` | `RN-28-1_ADI.step` |
| `SW_PUSH-12mm` | `SW_PUSH-12mm_Wuerth-430476085716.step` |
| `VQFN-24-1EP_4x4mm_P0.5mm_EP2.5x2.5mm_ThermalVias` | `QFN-24-1EP_4x4mm_P0.5mm_EP2.6x2.6mm.step` |

Lỗ bắt vít, fiducial và điểm đo không có mô hình 3D vì không phải linh kiện.

## Dùng lại trong project khác

1. Chép thư mục `lib/` vào cạnh file `.kicad_pro` của project đó.
2. Vào **Preferences > Manage Symbol Libraries**, thẻ **Project Specific Libraries**, thêm `${KIPRJMOD}/lib/symbols/IoT_gateway_STM32F407.kicad_sym`.
3. Vào **Preferences > Manage Footprint Libraries**, cũng ở thẻ đó, thêm `${KIPRJMOD}/lib/footprints/IoT_gateway_STM32F407.pretty`.
4. Đặt nickname `IoT_gateway_STM32F407` cho cả hai, vì symbol gọi footprint theo tên này.

Không đổi tên thư mục `lib/`, vì đường dẫn 3D trong footprint là `${KIPRJMOD}/lib/3dmodels/`. Symbol chung như `R`, `C`, `LED` và các connector không gắn sẵn footprint, hãy chọn theo bảng ở trên. Với `ADM2861EBRNZ` cũng phải tự chọn footprint `RN-28-1_ADI-L`.

## Khác với thư viện gốc

- Via tản nhiệt của ESP32-C3-WROOM-02U (12 via) và LAN8720A (9 via) dùng lỗ 0.3 mm thay vì 0.2 mm.
- Footprint của ADM2861E bỏ dấu `*` bị in trùng ở chân 1.
- SW1 và J10 dùng mô hình 3D gần giống có sẵn trong KiCad, vì KiCad không có đúng mô hình của hai footprint này.
- Footprint filter của connector, domino và LED bỏ phần tên thư viện để khớp với tên thư viện chung ở đây.

## Nguồn và giấy phép

| Thành phần | Nguồn | Giấy phép |
| --- | --- | --- |
| Symbol, footprint, STEP của ADM2861E | Ultra Librarian | Theo điều khoản của Ultra Librarian |
| Symbol, footprint của TS-1187A-B-A-B | SnapEDA | Theo điều khoản của SnapEDA |
| `USB_C_Receptacle_HRO_TYPE-C-31-M-12.step` | [ebastler/marbastlib](https://github.com/ebastler/marbastlib), file gốc `CON_TYPE-C-31-M-12.step`, chỉ đổi tên | [CERN-OHL-P v2](https://github.com/ebastler/marbastlib/blob/main/LICENSE) |
| `SW_TS-1187A-B-A-B.step` | [MaloufSleep/ME-ESP8266](https://github.com/MaloufSleep/ME-ESP8266), file gốc `TS-1187A-B-A-B.step`, chỉ đổi tên | MIT, nội dung bên dưới |
| `RJ45_HR911105A.step` | Vẽ đơn giản theo kích thước footprint của KiCad, cao 13.4 mm. Chỉ để xem vị trí, không dùng để kiểm tra lắp vỏ | Thuộc project này |
| Phần còn lại | Thư viện chuẩn KiCad 10 | CC-BY-SA 4.0 kèm [ngoại lệ cho thiết kế điện tử](https://www.kicad.org/libraries/license/) |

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
