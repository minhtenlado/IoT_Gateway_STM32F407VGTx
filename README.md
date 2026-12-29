# STM32F407 IoT Gateway — 4-Layer PCB

**IoT gateway board based on the STM32F407VGTx, designed in KiCad 10: Ethernet, Wi-Fi, isolated RS485, four relay outputs, SPI flash and an onboard USB-C debug probe.**

![MCU](https://img.shields.io/badge/MCU-STM32F407VGTx-1664a3?style=flat-square)
![KiCad](https://img.shields.io/badge/Designed%20with-KiCad%2010-3156a3?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-4%20copper%20layers-147d64?style=flat-square)
![ERC and DRC](https://img.shields.io/badge/ERC%20%26%20DRC-0%20errors-2e7d32?style=flat-square)
![Hardware](https://img.shields.io/badge/Hardware-prototype%20pending-e7a12f?style=flat-square)

![STM32F407 IoT Gateway, ảnh 3D mặt trên](images/IoT_gateway_STM32F407.png)

> [!IMPORTANT]
> **Trạng thái:** schematic, PCB và file sản xuất đã xong; ERC và DRC trên KiCad 10.0.6 đều 0 lỗi. Bo **chưa được gia công, lắp ráp hay đo kiểm**, và repo chưa có firmware ứng dụng cho STM32F407 và ESP32-C3. Các việc còn lại nằm ở [mục 9](#9-project-status).

**Tải nhanh:** [Schematic PDF](schematic.pdf) · [Gerber + drill](production/STM32F407_IoT_Gateway_1.0.zip) · [BOM](production/bom.csv) · [Tọa độ linh kiện](production/positions.csv) · [Thư viện KiCad](lib/)

**Mục lục:** [1. Thông số](#1-specifications) · [2. Sơ đồ khối](#2-system-architecture) · [3. Đầu nối](#3-connectors--pinout) · [4. Chân STM32F407](#4-stm32f407-pin-map) · [5. Nguồn](#5-power) · [6. PCB](#6-pcb) · [7. Nạp và debug](#7-programming--debugging) · [8. Thư mục](#8-project-files) · [9. Trạng thái](#9-project-status) · [10. An toàn](#10-safety) · [11. Giấy phép](#11-license)

## 1. Specifications

| Hạng mục | Thông số |
| --- | --- |
| Vi điều khiển chính | **STM32F407VGTx** (U3): Cortex-M4F 168 MHz, 1 MB flash, 192 KB SRAM |
| Ethernet | 10/100 Mbps, PHY **LAN8720A** (U6) nối RMII, cổng RJ45 có sẵn biến áp (J14) |
| Wi-Fi, Bluetooth LE | **ESP32-C3-WROOM-02U** (U14), 2.4 GHz, cần gắn anten ngoài vào module |
| RS485 | **ADM2861E** (U10), cách ly cả tín hiệu lẫn nguồn, half-duplex, tối đa 500 kbps |
| Relay | 4 kênh SPDT (K1–K4), cuộn 12 V, lái bằng **ULN2003A** (U11), mỗi kênh một LED báo |
| Flash ngoài | **W25Q128JVS** (U4), SPI NOR 16 MB |
| Cảm biến | **TMP1075** (U12) đo nhiệt độ bo, **INA226** (U13) đo điện áp và dòng của đường 12 V |
| RTC | Thạch anh 32.768 kHz, pin dự phòng CR2032 |
| GPIO | 46 chân của U3 đưa ra ba header 2×10, logic 3.3 V |
| Nạp và debug | Khối debug **STM32F103CBTx** (U1) nối USB-C, kèm header nạp riêng cho từng vi điều khiển |
| Nguồn vào | Jack 12 VDC, có cầu chì 2 A, diode chống ngược cực và TVS chống xung |
| PCB | 146 × 102 mm, 4 lớp, dày 1.6 mm, linh kiện nằm hết ở mặt trên |

## 2. System Architecture

```mermaid
flowchart LR
    PC["Máy tính"] -->|"USB-C J2"| U1["U1 STM32F103CBTx<br/>khối debug"]
    U1 <-->|"SWD, UART"| U3["U3 STM32F407VGTx<br/>vi điều khiển chính"]
    U3 <-->|"RMII"| U6["U6 LAN8720A"]
    U6 --- J14["RJ45 J14"]
    U3 <-->|"UART4"| U10["U10 ADM2861E<br/>cách ly"]
    U10 --- J5["RS485 J5"]
    U3 -->|"4 GPIO"| U11["U11 ULN2003A"]
    U11 --> K["Relay K1–K4<br/>domino J6–J9"]
    U3 <-->|"USART2, JP1, JP2"| U14["U14 ESP32-C3"]
    U14 --- ANT["Anten ngoài"]
    U3 <-->|"SPI2"| U4["U4 W25Q128<br/>flash 16 MB"]
    U3 <-->|"I2C1"| S["U12 TMP1075<br/>U13 INA226"]
    U3 --- G["46 GPIO<br/>J4, J11, J12"]
```

## 3. Connectors & Pinout

Mọi đầu nối nằm ở mép bo. Tên chân của các header in ở cả hai mặt.

| Đầu nối | Vị trí | Dùng cho | Thứ tự chân |
| --- | --- | --- | --- |
| **J10** | Mép trái | Nguồn vào 12 VDC | Cực dương ở giữa |
| **J14** | Mép trái | Ethernet | RJ45 |
| **J13** | Mép trái | Nạp ESP32-C3 qua UART0 | 1 `3V3` · 2 `GND` · 3 `RX` · 4 `TX` · 5 `BOOT` |
| **J4** | Mép trên | GPIO cổng B, C, D | Bảng bên dưới |
| **J15** | Mép trên | SWD của **U3**, nhãn `SWD F407` | 1 `3V3` · 2 `DIO` · 3 `GND` · 4 `CLK` · 5 `RST` |
| **J1** | Mép trên | SWD của **U1**, nhãn `SWD F103` | 1 `3V3` · 2 `DIO` · 3 `GND` · 4 `CLK` · 5 `RST` |
| **J2** | Mép phải | USB-C, nối vào U1 | USB 2.0 |
| **J5** | Mép phải | RS485 | 1 `A` · 2 `B` · 3 `GND` phía bus |
| **J6–J9** | Mép dưới | Tiếp điểm relay 1–4 | 1 `NO` · 2 `COM` · 3 `NC` |
| **J11** | Mép dưới | GPIO cổng D, E | Bảng bên dưới |
| **J12** | Mép dưới | GPIO cổng A, B | Bảng bên dưới |

### Header GPIO

Ba bảng vẽ đúng vị trí chân khi nhìn từ mặt linh kiện. Chân 1 ở góc dưới bên trái.

**J4**

| Chân chẵn | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Hàng trên** | PB14 | PC7 | PC13 | PD3 | PD12 | PB15 | PC8 | PD0 | PD4 | GND |
| **Hàng dưới** | 3V3 | PC0 | PC9 | PD1 | PD7 | GND | PC6 | PC12 | PD2 | GND |
| Chân lẻ | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 |

**J11**

| Chân chẵn | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Hàng trên** | PD13 | PE1 | PE6 | PE14 | GND | PD14 | PE3 | PE7 | PE15 | GND |
| **Hàng dưới** | 3V3 | PD15 | PE4 | PE12 | GND | GND | PE0 | PE5 | PE13 | 3V3 |
| Chân lẻ | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 |

**J12**

| Chân chẵn | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Hàng trên** | PA0 | PA6 | PA11 | PB1 | GND | PA3 | PA8 | PA12 | PB2 | 3V3 |
| **Hàng dưới** | 3V3 | PA4 | PA9 | PA15 | PB4 | GND | PA5 | PA10 | PB0 | PB5 |
| Chân lẻ | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 17 | 19 |

### Nút nhấn, jumper và LED

| Ký hiệu | Chức năng |
| --- | --- |
| **SW1** `RESET` | Reset U3 |
| **S1** `ESP BOOT`, **S2** `ESP RESET` | Đưa ESP32-C3 vào chế độ nạp |
| **SW2** `VTREF` | Đưa 3.3 V của U3 vào mạch đo điện áp đích của U1 (chân PA0) |
| **JP1**, **JP2** | Đóng để nối UART giữa U3 và ESP32-C3 |
| **JP3-120R1** | Đóng để nối điện trở đầu cuối RS485 120 Ω |
| **JP4-bias1**, **JP4-bias2** | Đóng cả hai để phân cực bus RS485: B xuống GND bus, A lên 3.3 V cách ly, mỗi bên 330 Ω |
| **D12** xanh lá, **D13** đỏ | Có nguồn 12 V, có nguồn USB-C |
| **D1** đỏ, **D2** xanh dương | Trạng thái của U1 |
| **D8–D11** | Relay 1–4 đang đóng |
| **BT1** | Pin CR2032 cho RTC, cực dương quay lên. VBAT của U3 chỉ lấy từ pin này nên cần lắp pin |

## 4. STM32F407 Pin Map

### Chân đã dùng trên bo

| Khối | Chân U3 | Ghi chú cho firmware |
| --- | --- | --- |
| Clock | PH0, PH1 · PC14, PC15 | HSE 8 MHz (Y4) · LSE 32.768 kHz (Y3) |
| Ethernet RMII | PA1 `REF_CLK` · PA2 `MDIO` · PC1 `MDC` · PA7 `CRS_DV` · PC4 `RXD0` · PC5 `RXD1` · PB11 `TX_EN` · PB12 `TXD0` · PB13 `TXD1` | Địa chỉ PHY là 0. LAN8720A cấp xung 50 MHz cho `REF_CLK` |
| Reset LAN8720A | PE2 | Tích cực mức thấp. Giữ thấp ít nhất 100 µs và không nhả sớm hơn 25 ms sau khi có nguồn |
| ESP32-C3 | PD5 `TX` · PD6 `RX` | USART2. Phía ESP32-C3 là IO6 `RX`, IO7 `TX` |
| RS485 | PC10 `TX` · PC11 `RX` · PD10 `DIR` | UART4. `DIR` mức cao là phát, mức thấp là nhận |
| Cổng COM ảo | PD8 `TX` · PD9 `RX` | USART3, đi qua U1 ra USB-C |
| Relay 1, 2, 3, 4 | PE8 · PE9 · PE10 · PE11 | Mức cao là đóng relay. Có điện trở kéo xuống nên relay nhả khi U3 reset |
| Flash W25Q128 | PB10 `SCK` · PC2 `MISO` · PC3 `MOSI` · PB9 `CS` | SPI2, `CS` lái bằng GPIO |
| TMP1075, INA226 | PB6 `SCL` · PB7 `SDA` | I2C1, địa chỉ 7 bit `0x48` và `0x40` |
| Ngõ cảnh báo | PB8 (TMP1075) · PD11 (INA226) | Kéo lên 10 kΩ, tích cực mức thấp |
| Debug | PA13 `SWDIO` · PA14 `SWCLK` · PB3 `SWO` | Dùng chung cho J15 và U1; `SWO` chỉ nối tới U1 |

BOOT0 được kéo xuống GND, nên U3 luôn khởi động từ flash.

### Ngoại vi còn trống trên header

| Ngoại vi | Chân | Vị trí |
| --- | --- | --- |
| USART1 | PA9 `TX` · PA10 `RX` | J12-5 · J12-15 |
| USART6 | PC6 `TX` · PC7 `RX` | J4-13 · J4-4 |
| CAN1 | PD0 `RX` · PD1 `TX` | J4-16 · J4-7 (cần thêm transceiver) |
| SPI1 | PA5 `SCK` · PA6 `MISO` · PB5 `MOSI` · PA4 `NSS` | J12-13 · J12-4 · J12-19 · J12-3 |
| I2C3 | PA8 `SCL` · PC9 `SDA` | J12-14 · J4-5 |
| USB OTG FS | PA11 `DM` · PA12 `DP` | J12-6 · J12-16 |
| SDIO 1 bit | PC8 `D0` · PC12 `CK` · PD2 `CMD` | J4-14 · J4-15 · J4-17 |
| DAC | PA4 · PA5 | J12-3 · J12-13 |
| ADC | PA0 · PA3 · PA4 · PA5 · PA6 · PB0 · PB1 · PC0 | J12-2 · J12-12 · J12-3 · J12-13 · J12-4 · J12-17 · J12-8 · J4-3 |
| TIM3 PWM | PC6 · PC7 · PC8 · PC9 | J4-13 · J4-4 · J4-14 · J4-5 |
| TIM4 PWM | PD12 · PD13 · PD14 · PD15 | J4-10 · J11-2 · J11-12 · J11-3 |

Mỗi chân chỉ giữ được một chức năng tại một thời điểm, ví dụ dùng SPI1 thì không dùng DAC.

## 5. Power

| Đường nguồn | Tạo từ | Cấp cho |
| --- | --- | --- |
| `+12V_PROTECTED` | J10 → cầu chì F1 → diode chống ngược cực D5 → điện trở đo dòng R56 | Hai mạch buck, cuộn relay |
| `+3V3_SYS` | **AP63203** (U7), buck 3.3 V, IC định mức 2 A | U3, ESP32-C3, Ethernet, RS485, flash, cảm biến, các header |
| `+5V_BUCK` | **AP63205** (U8), buck 5 V, IC định mức 2 A | Khối debug, qua D3 |
| `+3V3_STLINK` | **AP2112K-3.3** (U9), lấy từ `+5V_BUCK` hoặc USB-C | U1 |
| `RS485_VISO` | ADM2861E (U10), 3.3 V cách ly | Phía bus RS485 |

> [!WARNING]
> - Cấp **12 VDC, không vượt quá 15 V**. TVS D6 (SMBJ15CA) chỉ chịu điện áp liên tục tới 15 V.
> - **USB-C chỉ cấp nguồn cho U1.** U3, ESP32-C3 và Ethernet chỉ chạy khi có 12 V.

INA226 đo toàn bộ dòng lấy từ 12 V qua R56 = 20 mΩ, thang đo ±4.096 A, mỗi bước 0.125 mA.

## 6. PCB

| Thông số | Giá trị |
| --- | --- |
| Kích thước | 146 × 102 mm, 4 lỗ vít M3, 3 fiducial |
| Stackup | JLC04161H-3313A |
| Cách đi dây | Kiểu X-Y: mặt trên đi ngang, mặt dưới đi dọc; dây ra header đi thành bó song song |
| Track, khoảng hở | Nhỏ nhất 0.2 mm và 0.18 mm (riêng giữa các chân U5 là 0.15 mm) |
| Via | 0.6 mm, lỗ khoan 0.3 mm |
| Cặp Ethernet TX, RX | Vi sai 100 Ω: rộng 0.2187 mm, cách 0.2 mm, không đổi lớp |
| Cặp USB D+, D− | Vi sai 90 Ω (tính được 91–93 Ω): rộng 0.28 mm, cách 0.22 mm, không đổi lớp |
| Vùng RS485 | Cách phía logic ít nhất 7.4 mm trên cả 4 lớp, có GND bus riêng |
| Tiếp điểm relay | Cách mạch điều khiển ít nhất 3.2 mm, có rãnh cắt hai bên chân COM |

| Phối cảnh | Mặt dưới |
| :---: | :---: |
| ![Ảnh 3D phối cảnh](images/IoT_gateway_STM32F407%281%29.png) | ![Ảnh 3D mặt dưới](images/IoT_gateway_STM32F407%282%29.png) |

| `F.Cu`: linh kiện, tín hiệu đi ngang | `In1.Cu`: GND |
| :---: | :---: |
| ![Lớp F.Cu](images/F_cu.png) | ![Lớp In1.Cu](images/In1_cu.png) |

| `In2.Cu`: nguồn 3.3 V | `B.Cu`: tín hiệu đi dọc |
| :---: | :---: |
| ![Lớp In2.Cu](images/In2_cu.png) | ![Lớp B.Cu](images/B_cu.png) |

| Gộp bốn lớp | Bố trí linh kiện |
| :---: | :---: |
| ![Gộp bốn lớp đồng](images/F_in1_in2_B.png) | ![Bố trí linh kiện](images/footprint.png) |

Ảnh được dựng từ file KiCad, chưa phải ảnh bo thật. Mô hình 3D của cổng RJ45 chỉ là hình đơn giản để xem vị trí.

## 7. Programming & Debugging

Bo có ba vi điều khiển, mỗi con một header nạp:

| Header | Nạp cho | Công cụ |
| --- | --- | --- |
| **J15** | U3, STM32F407 (ứng dụng chính) | ST-Link hoặc probe SWD khác |
| **J1** | U1, STM32F103 (khối debug) | ST-Link hoặc probe SWD khác |
| **J13** | U14, ESP32-C3 (Wi-Fi) | Bộ chuyển USB–UART mức 3.3 V |

> [!CAUTION]
> J15 và J1 có cùng thứ tự chân. Đọc nhãn `SWD F407` hoặc `SWD F103` trên bo trước khi cắm. Cấp nguồn bo bằng jack 12 V, không cấp qua chân `3V3` của bộ nạp.

**Lần đầu cấp nguồn:** dùng nguồn 12 V có giới hạn dòng, đo chân 1 của J15 và chân 1 của J1. Cả hai phải khoảng 3.3 V rồi mới nạp firmware.

### U3 qua J15

```bash
# STM32CubeProgrammer
STM32_Programmer_CLI -c port=SWD -w firmware.bin 0x08000000 -v -rst

# hoặc OpenOCD
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg -c "program firmware.elf verify reset exit"
```

### ESP32-C3 qua J13

1. Nối `RX` của J13 với `TX` của bộ chuyển, `TX` với `RX`, và nối chung `GND`.
2. Giữ **ESP BOOT**, nhấn rồi nhả **ESP RESET**, sau đó nhả **ESP BOOT**.
3. Nạp bằng ESP-IDF:

```bash
idf.py set-target esp32c3
idf.py -p COM5 flash monitor    # đổi COM5 thành cổng của bộ chuyển
```

Nhấn **ESP RESET** để chạy chương trình vừa nạp.

### U3 qua USB-C

U1 cần có firmware trước thì USB-C mới nạp được U3. Repo kèm mã nguồn [dap42](https://github.com/devanlai/dap42) trong [`firrmware_STLINKV2/`](firrmware_STLINKV2/), một firmware CMSIS-DAP nguồn mở. Cấu hình `STLINKV2-1` của nó trùng chân với U1:

| Chức năng | Chân trong dap42 | U1 trên bo |
| --- | --- | --- |
| SWDIO, SWCLK, reset | PB14, PB13, PB0 | PB14, PB13, PB0 → PA13, PA14, NRST của U3 |
| Cổng COM ảo | PA2 `TX`, PA3 `RX` | PA2 → PD9, PA3 ← PD8 của U3 |
| Bật điện trở kéo lên USB D+ | PA15 | PA15, qua Q1 |
| LED | PA9 | PA9 (D1, D2) |
| Thạch anh | 8 MHz | Y1, 8 MHz |
| SWO | Chưa hỗ trợ | PA10 ← PB3 của U3 |

**Build** trên Ubuntu hoặc WSL:

```bash
sudo apt install git make python3 gcc-arm-none-eabi libnewlib-arm-none-eabi
cd firrmware_STLINKV2
git clone https://github.com/libopencm3/libopencm3.git libopencm3
git -C libopencm3 checkout 3a85f91ed8bfe3322cda4ccec63eae2717f67f00
make DAP103-NUCLEO.bin
```

**Nạp vào U1** qua J1:

```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg -c "program build/DAP103-NUCLEO.bin verify reset exit 0x08000000"
```

**Nạp U3** qua USB-C, bo phải có 12 V:

```bash
openocd -f interface/cmsis-dap.cfg -f target/stm32f4x.cfg -c "program firmware.elf verify reset exit"
```

> [!NOTE]
> Firmware này đã build được và đã đối chiếu chân với schematic, nhưng **chưa chạy thử trên bo thật**. dap42 không phải firmware ST-LINK của ST: dùng với OpenOCD hoặc pyOCD, STM32CubeProgrammer không nhận.

## 8. Project Files

```text
IoT_Gateway_STM32F407VGTx/
├── IoT_gateway_STM32F407.kicad_pro     # mở file này trước
├── IoT_gateway_STM32F407.kicad_sch     # schematic, trang gốc
├── STLINK_V2.kicad_sch                 # trang khối debug U1 và USB-C
├── Ethernet.kicad_sch                  # trang Ethernet
├── IoT_gateway_STM32F407.kicad_pcb     # PCB 4 lớp
├── IoT_gateway_STM32F407.kicad_dru     # luật khoảng cách cho RS485, relay, RJ45
├── sym-lib-table, fp-lib-table         # khai báo thư viện, trỏ vào lib/
├── lib/                                # symbol, footprint, mô hình 3D
├── schematic.pdf                       # schematic, 3 trang
├── images/                             # ảnh 3D và ảnh từng lớp
├── production/                         # Gerber, drill, BOM, tọa độ, netlist
└── firrmware_STLINKV2/                 # mã nguồn dap42 cho U1
```

### Mở project

1. Cài **KiCad 10** trở lên. Các bản cũ hơn không mở được file này.
2. Tải repo về, hoặc chạy `git clone https://github.com/minhtenlado/IoT_Gateway_STM32F407VGTx.git`.
3. Mở `IoT_gateway_STM32F407.kicad_pro`.

Không cần cài thêm thư viện: symbol, footprint và mô hình 3D đều nằm trong [`lib/`](lib/). Khi sao chép, giữ `lib/` nằm cạnh file `.kicad_pro`.

### Đặt bo

Tải `production/STM32F407_IoT_Gateway_1.0.zip` lên trang đặt bo, chọn 4 lớp, dày 1.6 mm, stackup JLC04161H-3313A. JLCPCB xếp stackup này vào loại "Special" nên cần xem giá trước. Khi đặt lắp ráp, lưu ý `bom.csv` mới có mã LCSC cho Y1 và Y4.

## 9. Project Status

**Đã xong**

- [x] Schematic 3 trang, ERC 0 lỗi, 0 cảnh báo.
- [x] PCB 4 lớp, DRC 0 lỗi, 0 dây hở, khớp schematic. Còn 4 cảnh báo cố ý vì nét in của J10 và J2 nhô ra mép bo.
- [x] Thư viện nằm trọn trong project, mở được trên máy không cài thư viện KiCad.
- [x] Gerber, drill, BOM và file tọa độ linh kiện.
- [x] Build được firmware dap42 cho U1.

**Trước khi đặt bo**

- [ ] So footprint J14 với cổng RJ45 HR911105A thật.
- [ ] Chọn mã đặt hàng cho Y2 (25 MHz, CL 10–12 pF) và Y3 (32.768 kHz, CL 7 pF).
- [ ] Điền mã đặt hàng còn thiếu vào `bom.csv`.
- [ ] Chốt có thêm hay không: TVS cho cổng RS485, snubber cho tiếp điểm relay, đường cấp VBAT từ 3.3 V.

**Sau khi lắp mẫu**

- [ ] Đo các đường nguồn, dòng tiêu thụ và nhiệt độ của U7, U8.
- [ ] Nạp thử cả ba vi điều khiển và debug U3 qua USB-C.
- [ ] Thử Ethernet, Wi-Fi, RS485, relay, flash, cảm biến và RTC.
- [ ] Viết firmware ứng dụng cho STM32F407 và ESP32-C3.

## 10. Safety

> [!WARNING]
> **Không đấu điện lưới vào J6–J9 khi chưa kiểm chứng.** Chân COM và chân cuộn dây của relay chỉ cách nhau 3.2 mm do sơ đồ chân relay quyết định. Datasheet SANYOU SRD ghi độ bền điện môi giữa cuộn dây và tiếp điểm là 1500 VAC trong 1 phút. Bo cũng chưa có cầu chì và snubber cho phía tiếp điểm.

- **RS485:** ADM2861E chịu cách ly 5.7 kV rms, nhưng khoảng hở đồng trên bo là 7.4 mm. Mức cách ly của cả bo phải đánh giá theo tiêu chuẩn áp dụng.
- **GPIO, UART, SWD:** logic 3.3 V, không nối tín hiệu 5 V trực tiếp vào header.
- File sản xuất là tài liệu thiết kế, không phải chứng nhận an toàn.

## 11. License

- **Phần cứng:** repo chưa có file `LICENSE`, nên việc công khai không đồng nghĩa với cho phép sao chép, sửa đổi hay thương mại hóa.
- **Thư viện và mô hình 3D của bên thứ ba:** giữ giấy phép riêng, xem [`lib/README.md`](lib/README.md).
- **dap42:** giấy phép ISC, một số phần theo Apache-2.0 và LGPLv3, xem [`firrmware_STLINKV2/LICENSE`](firrmware_STLINKV2/LICENSE).

---

**Designed by Phan Huynh Van Do** · **HW Rev 1.0** · **2026**
