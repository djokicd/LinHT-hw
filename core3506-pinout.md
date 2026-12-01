# Core3506 pinout — LinHT (MCM-iMX93 replacement)

This document maps every LinHT signal to the **Luckfox Core3506** System-on-Module
(Rockchip RK3506B, 3x Cortex-A7 + Cortex-M0, 512 MB DDR3L), which replaces the
CompuLab MCM-iMX93 used up to Rev D. The module is on a small mezzanine adapter
(`core3506-adapter/`) that plugs into four Molex SlimStack receptacles on LinHT
(J18–J21 in `soc.kicad_sch`). Module symbol `Core3506:Core3506`, footprint
`parts:Core3506`.

**Target variant: Core35060808** (8 GB eMMC on the module). On this variant:

- The **GPIO3 bank, pins 91–99, runs at 1.8 V**. LinHT uses it for the LG77L GNSS
  (1.8 V VDD_IO) and JACK_DETECT (pulled up to +1V8 by R3).
  Note: the column headers in Luckfox's `Core3506-PinOut.xls` are swapped. The
  remark in the same file and the option resistors R104/R152 in the Lyra Pi
  schematic both show 1.8 V for the eMMC variant.
- **Pins 101–106 (SDMMC) are not connected** when eMMC is fitted.
- Every other GPIO is 3.3 V. DSI pins 1–8 are 1.8 V output-only and unused.

Signal directions are from the SoM side. "Function used" is the RK3506 mux
function the device tree must select; `RM_IO` entries go through the Rockchip
Matrix IO and can be moved to any other RM_IO pin in software if layout needs it.

## Assigned pins

The module sits on the `core3506-adapter` board, which carries every used pin to
the four SlimStack connectors (see "Mezzanine adapter" below). The connector
column gives adapter plug pin / LinHT receptacle pin; GND and +5V use the
remaining contacts.

| Pin | Core3506 pin | Function used | LinHT net | IO | Adapter plug / LinHT receptacle | Was on MCM-iMX93 | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 30 | GPIO1_D0/LCDC_D3 | GPIO1_D0 | KBD D1 | 3.3V | J1.6 / J18.55 | 51 (1.8 V) | keypad matrix ({KBD} bus) |
| 31 | GPIO1_C7/LCDC_D4 | GPIO1_C7 | KBD D2 | 3.3V | J1.5 / J18.56 | 52 (1.8 V) |  |
| 32 | GPIO1_C6/LCDC_D5 | GPIO1_C6 | KBD D3 | 3.3V | J1.8 / J18.53 | 53 (1.8 V) |  |
| 33 | GPIO1_C5/LCDC_D6 | GPIO1_C5 | KBD D4 | 3.3V | J1.7 / J18.54 | 54 (1.8 V) |  |
| 34 | GPIO1_C4/LCDC_D7 | GPIO1_C4 | KBD D5 | 3.3V | J1.10 / J18.51 | 55 (1.8 V) |  |
| 35 | GPIO1_C3/RM_IO28/SAI2_SDO_M1 | PWM (RM_IO28) | KBD_PWM | 3.3V | J1.9 / J18.52 | 95 TPM4 | keypad backlight |
| 36 | GPIO1_C2/RM_IO27/SAI2_SDI_M1 | I2C SCL (RM_IO27) | I2C_SCL | 3.3V | J1.11 / J18.50 | 97 I2C3 | R25 47k to +3V3 |
| 37 | GPIO1_C1/SAI2_MCLK_M1/LCDC_D10 | GPIO1_C1 | KBD D6 | 3.3V | J1.13 / J18.48 | 56 (1.8 V) |  |
| 38 | GPIO1_C0/LCDC_D11 | GPIO1_C0 | KBD D7 | 3.3V | J1.17 / J18.44 | 57 (1.8 V) |  |
| 39 | GPIO1_B7/LCDC_D12 | GPIO1_B7 | KBD D8 | 3.3V | J1.23 / J18.38 | 58 (1.8 V) |  |
| 40 | GPIO1_B6/LCDC_D13 | GPIO1_B6 | KBD D9 | 3.3V | J1.27 / J18.34 | 59 (1.8 V) |  |
| 41 | GPIO1_B5/LCDC_D14 | GPIO1_B5 | LED_A | 3.3V | J1.33 / J18.28 | 124 | status LED |
| 42 | GPIO1_B4/LCDC_D15 | GPIO1_B4 | LED_B | 3.3V | J1.37 / J18.24 | 125 | status LED |
| 43 | GPIO1_B3/RM_IO26/SAI2_LRCK_M1 | SPI1_CSN0 (RM_IO26) | SPI_CS_LCD | 3.3V | J1.43 / J18.18 | 129 | LCD |
| 44 | GPIO1_B2/RM_IO25/SAI2_SCLK_M1 | SPI1_CLK (RM_IO25) | SPI1_SCK | 3.3V | J1.47 / J18.14 | 108 SPI6 | LCD |
| 45 | GPIO1_B1/RM_IO24/UART5_CTSN_M1 | SPI1_MOSI (RM_IO24) | SPI1_MOSI | 3.3V | J1.53 / J18.8 | 128 SPI6 | LCD SDA |
| 46 | GPIO1_B0/LCDC_D19 | GPIO1_B0 | LIGHT | 3.3V | J1.55 / J18.6 | 118 | flashlight |
| 48 | GPIO1_A7/LCDC_D20 | GPIO1_A7 | LCD_RS | 3.3V | J1.58 / J18.3 | 119 |  |
| 49 | GPIO1_A6/LCDC_D21 | GPIO1_A6 | EXT_PTT | 3.3V | J1.57 / J18.4 | 112 (1.8 V) | enable pull-up |
| 50 | GPIO1_A5/LCDC_D22 | GPIO1_A5 | INT_PTT | 3.3V | J1.60 / J18.1 | 113 (1.8 V) | enable pull-up |
| 52 | GPIO1_A3/LCDC_CLK | GPIO1_A3 | RF_ATT_LE2 | 3.3V | J1.59 / J18.2 | 104 |  |
| 53 | GPIO1_A2/LCDC_HSYNC | GPIO1_A2 | CODEC_RST | 3.3V | J3.6 / J20.35 | 110 (1.8 V) | R54 pull-up now to +3V3 |
| 54 | GPIO1_A1/LCDC_VSYNC | GPIO1_A1 | RTC_INT | 3.3V | J3.5 / J20.36 | new | RV-3028-C7 ~INT, R pull-up to +3V3 |
| 56 | GPIO0_C7/RM_IO23/UART0_RX | UART0_RX | UART_RX | 3.3V | J3.8 / J20.33 | 64 UART1 | debug console (RK3506 default) |
| 57 | GPIO0_C6/RM_IO22/UART0_TX | UART0_TX | UART_TX | 3.3V | J3.7 / J20.34 | 63 UART1 | debug console (RK3506 default) |
| 58 | GPIO0_C4/RM_IO20 | PWM (RM_IO20) | LCD_PWM | 3.3V | J3.10 / J20.31 | 99 TPM3 | backlight |
| 59 | GPIO0_C3/RM_IO19/SPI0_CSN0 | SPI0_CSN0 | SPI_CS_RF | 3.3V | J3.9 / J20.32 | 120 | hardware CS or GPIO |
| 60 | GPIO0_C2/RM_IO18/SPI0_MISO | SPI0_MISO | SPI0_MISO | 3.3V | J3.12 / J20.29 | 121 SPI3 |  |
| 61 | GPIO0_C1/RM_IO17/SPI0_MOSI | SPI0_MOSI | SPI0_MOSI | 3.3V | J3.11 / J20.30 | 123 SPI3 |  |
| 62 | GPIO0_C0/RM_IO16/SPI0_CLK | SPI0_CLK | SPI0_SCK | 3.3V | J3.14 / J20.27 | 122 SPI3 | SX1255 SPI |
| 63 | GPIO0_B7/RM_IO15/SPI0_CSN1 | GPIO0_B7 | RF_RST | 3.3V | J3.13 / J20.28 | 115 |  |
| 64 | GPIO0_B6/RM_IO14/SPI1_CSN0 | GPIO0_B6 | RF_SW_CTRL | 3.3V | J3.16 / J20.25 | 103 |  |
| 65 | GPIO0_B5/RM_IO13/SAI1_SDO1 | GPIO0_B5 | RF_PA_ENABLE | 3.3V | J3.15 / J20.26 | 111 (1.8 V) | now 3.3 V gate drive for Q2/Q6 (was 1.8 V) |
| 66 | GPIO0_B4/RM_IO12/SAI1_SDO0 | SAI1_SDO0 | I2S0_DOUT | 3.3V | J3.17 / J20.24 | 66 SAI1 | to SX1255 I2S_BB_DATA_IN |
| 67 | GPIO0_B3/RM_IO11/SAI1_SDI | SAI1_SDI | I2S0_DIN | 3.3V | J3.21 / J20.20 | 131 SAI1 | from SX1255 I2S_BB_DATA_OUT |
| 68 | GPIO0_B2/RM_IO10/SAI1_LRCK | SAI1_LRCK | I2S0_WS | 3.3V | J3.25 / J20.16 | 126 SAI1 |  |
| 69 | GPIO0_B1/RM_IO9/SAI1_SCLK | SAI1_SCLK | I2S0_CLK | 3.3V | J3.31 / J20.10 | 132 SAI1 | SX1255 IQ, SAI1 slave |
| 70 | GPIO0_B0/RM_IO8/SAI1_MCLK | GPIO0_B0 | RF_ATT_DATA | 3.3V | J3.35 / J20.6 | 107 |  |
| 72 | GPIO0_A7/RM_IO7/SAI0_SDI3 | GPIO0_A7 | RF_ATT_CLK | 3.3V | J4.6 / J21.35 | 106 |  |
| 73 | GPIO0_A6/RM_IO6/SAI0_SDI2 | GPIO0_A6 | RF_ATT_LE1 | 3.3V | J4.5 / J21.36 | 105 |  |
| 74 | GPIO0_A5/RM_IO5/SAI0_SDI1 | I2C SDA (RM_IO5) | I2C_SDA | 3.3V | J4.8 / J21.33 | 98 I2C3 | R26 47k to +3V3 |
| 75 | GPIO0_A4/RM_IO4/SAI0_SDI0 | SAI0_SDI0 | I2S1_DIN | 3.3V | J4.7 / J21.34 | 116 SAI3 | from codec DOUT |
| 76 | GPIO0_A3/RM_IO3/SAI0_SDO | SAI0_SDO | I2S1_DOUT | 3.3V | J4.10 / J21.31 | 117 SAI3 | to codec DIN |
| 77 | GPIO0_A2/RM_IO2/SAI0_MCLK | GPIO0_A2 | STBY (~5V_OFF_REQ) | 3.3V | J4.9 / J21.32 | 16 PMIC_STBY_REQ | ~5V_OFF_REQ to PMU PA1, active low; pin has a default pull-up |
| 78 | GPIO0_A1/RM_IO1/SAI0_SCLK | SAI0_SCLK | I2S1_CLK | 3.3V | J4.12 / J21.29 | 101 SAI3 | TLV320AIC3100 BCLK |
| 79 | GPIO0_A0/RM_IO0/SAI0_LRCK | SAI0_LRCK | I2S1_WS | 3.3V | J4.11 / J21.30 | 47 SAI3 | TLV320AIC3100 WCLK |
| 80 | NPOR_L | NPOR_L | ~RST (SOM_RST) | - | J4.14 / J21.27 | 14 SYS_NRST | PMU PA4 SOM_RST; pulled up inside the module, drive LOW or Hi-Z only |
| 82 | GPIO0_D0/OSC_CLK_OUT | GPIO0_D0 (1.8 V) | SIDE_BTN | 1.8V | J4.13 / J21.28 | 114 (1.8 V) | SIDE_BTN_OUT from PMU PC0 (open drain), enable pull-up; 1.8 V as on the i.MX93 |
| 85, 86, 87 | VCC5V0_SYS | VCC5V0_SYS | +5V | - | J4.35,36,37,38,39,40 (plug pins) | 4, 6, 11, 15 (V_SOM) | 5 V from TPS565242 (was V_SOM) |
| 91 | GPIO3_B6/RMII1_RXDV/SAI2_MCLK_M0 | GPIO3_B6 | GNSS_RST | 1.8V | J4.27 / J21.14 | 83 | 1.8 V |
| 92 | GPIO3_B5/UART5_RTSN_M0 | GPIO3_B5 | GNSS_WAKEUP | 1.8V | J4.30 / J21.11 | 85 | 1.8 V |
| 93 | GPIO3_B4/UART5_TX_M0 | UART5_TX_M0 | GNSS_TX | 1.8V | J4.29 / J21.12 | 84 UART3 | to LG77L RXD, 1.8 V |
| 94 | GPIO3_B3/UART5_RX_M0 | UART5_RX_M0 | GNSS_RX | 1.8V | J4.32 / J21.9 | 88 UART3 | from LG77L TXD, 1.8 V |
| 95 | GPIO3_B2/UART5_CTSN_M0 | GPIO3_B2 | GNSS_PPS | 1.8V | J4.31 / J21.10 | 87 | 1.8 V |
| 96 | GPIO3_B1/SAI2_LRCK_M0 | GPIO3_B1 | JACK_DETECT | 1.8V | J4.34 / J21.7 | 49 | R3 pull-up stays on +1V8 |
| 97 | GPIO3_B0/SAI2_SDO_M0 | GPIO3_B0 (1.8 V) | ON/OFF (~5V_ON_OUT) | 1.8V | J4.33 / J21.8 | 3 ONOFF | ~5V_ON_OUT from PMU PA5 (LOW/Hi-Z), enable pull-up |
| 108 | USB_OTG0_DP | USB_OTG0_DP | USB_DP | - | J2.20 / J19.11 | 139 |  |
| 109 | USB_OTG0_DN | USB_OTG0_DN | USB_DN | - | J2.19 / J19.12 | 140 |  |
| 112 | USB_OTG0_ID | USB_OTG0_ID | USB_ID | 3.3V | J2.14 / J19.17 | 1 | TP12 only |
| 113 | USB_OTG0_VBUSDET | USB_OTG0_VBUSDET | USB_VBUS_SENSE | 3.3V | J2.13 / J19.18 | 2 | R1/R2 divider from VBUS, 3.24 V at 5 V |
| 114 | SARADC_IN0/GPIO4_B0 (MASKROM) | SARADC_IN0 | MASKROM | 1.8V | J2.12 / J19.19 | 5 ALT_BOOT_USB (via USB_BOOT) | LOW at reset = MASKROM; Q7 pulls it low while PMU PA3 (USB_BOOT) is high |
| 115 | SARADC_IN1/GPIO4_B1 | SARADC_IN1 | VOL_POT | 1.8V | J2.11 / J19.20 | 10 ADC_IN0 | volume pot, 0-1.32 V; moved off SARADC_IN0 (boot strap) |

Ground: pins 3, 6, 9, 19, 26, 47, 71, 81, 88, 89, 90, 100, 107, 118. On the adapter, pins 3, 6, 9, 19 and 26
(top edge) are not connected because no trace can leave the top edge; the module
grounds them internally.

Not connected: 1, 2, 4, 5, 7, 8, 10, 11, 12, 13, 14, 15, 16, 17, 18, 20, 21, 22, 23, 24, 25, 27, 28, 29, 51, 55, 83, 84, 98, 99, 101, 102, 103, 104, 105, 106, 110, 111, 116, 117, 119, 120.
Free GPIO: 3.3 V pins 10–18 (GPIO2_B0..C0), 27–29 (RM_IO31..29), 51, 55;
1.8 V pins 98, 99. They are not taken to the connectors, so using one means an
adapter change. Avoid the FSPI pins 20–25: the boot ROM probes SPI flash on them.

## Why these choices

- **SPI1 via RM_IO for the LCD.** RK3506's SPI2 (on the RMII0 pins) is slave-only,
  so the display uses SPI1 routed through RM_IO. SPI0 stays dedicated to the SX1255,
  so display refreshes never delay RF register writes.
- **Native SAI pins for both I2S links.** SAI1 (pins 66–69) carries the SX1255 IQ
  stream (SX1255 is the clock master); SAI0 (pins 75, 76, 78, 79) drives the codec.
  The codec MCLK still comes from the 12 MHz Y2 oscillator; SAI0_MCLK is not used,
  so the former `I2S1_MCLK` sheet pin was removed.
- **STBY on GPIO0_A2 (pin 77)** because it is one of the few pins whose reset
  default is pull-up, so the active-low ~5V_OFF_REQ is not asserted while the SoM boots.
- **I2C and both PWMs via RM_IO**, since RK3506 has no fixed-pin I2C or PWM.

## Power, reset and boot

- **VCC5V0_SYS (85–87)** takes the existing +5 V rail (TPS565242) through six
  SlimStack contacts (0.3 A each, 1.8 A total), decoupled on LinHT by C62–C65.
  Luckfox specifies 5 V / 1 A. The adapter has no 5 V capacitor of its own.
- **VCC_3V3 (84) and VCC_1V8 (83)** are module outputs and are left unconnected;
  the carrier keeps its own +3V3 and +1V8 rails.
- **NPOR_L (80)** ← SOM_RST (PMU PA4). It is pulled up inside the module, so the PMU
  must only drive it LOW or leave it Hi-Z. Current firmware leaves it Hi-Z.
- **MASKROM (114, SARADC_IN0).** RK3506 enters MASKROM when SARADC_IN0 is LOW after
  reset; the pin is pulled up inside the module. Q7 (BSS138, gate pull-down R71) pulls
  it low while PMU PA3 (`USB_BOOT`) is HIGH, so **the existing active-high PMU
  firmware contract is unchanged**. The volume pot moved to SARADC_IN1 (115) so a
  pot at its end stop can never force MASKROM.
- **ON/OFF (97, 1.8 V)** ← ~5V_ON_OUT (PMU PA5, LOW/Hi-Z pulse). Use `gpio-keys`
  with `KEY_POWER`, active low, internal pull-up. **The PMU must only drive this pin
  LOW or leave it Hi-Z**: a 3.3 V HIGH would over-drive the 1.8 V GPIO3 bank.
- **STBY (77)** → ~5V_OFF_REQ (PMU PA1), active low. Use `gpio-poweroff`.
  The ATtiny now reads a 3.3 V level here (the i.MX93 PMIC_STBY_REQ level was unverified).
- **SIDE_BTN (82, 1.8 V)** ← PMU PC0 (open drain): input with internal pull-up.
  Same 1.8 V level as on the i.MX93. Again the PMU must only drive LOW or float.
  Both pins moved to the 1.8 V side of the module because the adapter cannot route
  out of the module's top edge (pins 1–30).

## RTC

The Core3506 has no backup-domain RTC input, so the old VCC_RTC feed (+3.3VP to
SoM pin 127) is replaced by **U15, a Micro Crystal RV-3028-C7** on the shared I2C bus:

- VDD from always-on +3.3VP, decoupled by C25 (moved from the old VCC_RTC pin).
- VBACKUP unused: 10 kΩ to VSS (R72), as the application manual requires.
- EVI tied to GND, CLKOUT not connected. CLKOUT defaults to 32.768 kHz;
  clear CLKOE in software to save current.
- ~INT to GPIO1_A1 (pin 54) with R73 100 kΩ to +3V3.
- I2C address **0x52**. Check it does not clash with the ATtiny826 PMU address.
- Linux driver: `rtc-rv3028`.

## Other schematic changes that come with the port

- **Codec IOVDD to +3V3 (audio sheet).** TLV320AIC3100 pin 2 (IOVDD) moved from the
  1.8 V `VDD` net to +3V3; DVDD (pin 3) stays on 1.8 V. On Rev C/D, IOVDD at 1.8 V
  was driven by 3.3 V I2S, 3.3 V I2C pull-ups and the 3.3 V Y2 MCLK, which exceeds
  the codec's IOVDD + 0.3 V input limit. R54 (reset pull-up) and C78 (now the IOVDD
  decoupler; place it at pin 2) moved to +3V3 with it. C44 keeps VDD through its
  own power symbol.
- **SD2 test points removed.** TP17–TP22 and the SD2_* sheet pins are gone: the SDMMC
  pins are not connected on the eMMC variant.
- **Signals that moved from 1.8 V to 3.3 V IO:** keypad D1–D9, EXT_PTT, INT_PTT,
  CODEC_RST, RF_PA_ENABLE. All are passive switches, open-drain sources or
  MOSFET gates. RF_PA_ENABLE now gives Q2/Q6 (BSS138) a 3.3 V gate drive instead of 1.8 V.

## Mezzanine adapter

The Core3506 does not fit on LinHT directly: the module needs a ~29.7 x 29.2 mm
cut-out for its bottom-side parts, which would remove the speaker pads J16/J17,
the keypad FPC J11 area and the PMU, and the castellated pads are 1.4 mm wider
than the room between the mounting holes H5/H7. So the module is soldered onto a
small adapter board, and the adapter plugs into LinHT.

**Adapter (`core3506-adapter/`)**: 43.9 x 39.6 mm, 4 layers, 1.0 mm thick.

- Layers: F = module pads and the +5V feed, In1 = GND plane, In2 = outer-row
  signals, B = inner-row signals and the plugs. Rules: 0.1 mm track / 0.1 mm
  clearance, 0.45/0.2 mm vias, 0.25 mm to the board edge.
- Module cut-out is the Luckfox one from the footprint.
- Half-round notches clear LinHT's H5/H7 screws (r = 2.0 mm) and the two 1.5 mm
  holes at (102.425, 147.3) and (143.625, 147.3) (r = 1.25 mm).
- Fully routed. Schematic ↔ PCB nets and all 170 mating contacts were checked by
  script; KiCad DRC has not been run. Fill the In1 zone (press B) before DRC.

**Connectors**: Molex SlimStack 0.40 mm pitch, 1.00 mm mated height.

| Adapter plug (B side) | LinHT receptacle (F side) | Size | Centre on LinHT (mm) | Rotation | Signals |
| --- | --- | --- | --- | --- | --- |
| J1 502430-6010 | J18 502426-6010 | 2x30 | 103.115, 129.750 | 270 | 21 |
| J2 502430-3010 | J19 502426-3010 | 2x15 | 141.835, 128.650 | 270 | 6 |
| J3 502430-4010 | J20 502426-4010 | 2x20 | 114.175, 154.710 | 0 | 17 |
| J4 502430-4010 | J21 502426-4010 | 2x20 | 131.375, 154.310 | 0 | 17 |

All contacts that do not carry a signal or +5V are GND (86 in total).

**Changes on LinHT**

- U1 replaced by J18–J21 (schematic and PCB). Pad nets come from the schematic, so
  KiCad shows the receptacles connected by ratsnest to the existing nets. **The
  routing from J18–J21 to the rest of LinHT is not done.** The old SoM fan-out
  inside the MCM area was deleted (418 track segments, 58 vias); tracks that ran
  into the area now end at its boundary.
- Board bottom edge moved from y = 150.0 to 157.6 mm (+7.6 mm) for J20/J21; corner
  arcs, side edges, panel tabs TAB3/TAB4 and the zone outlines moved with it. Zone
  fills were cleared: refill all zones (B) before DRC.
- Parts to move:
  - **C64** overlaps J18 and **R45** overlaps J19.
  - **Q5 (SOT-23, about 1.1 mm tall)** is partly under the adapter. The board-to-board
    gap is 1.0 mm. Move it out, or use a lower package (SOT-723, SC-89).
  - C62, C63, C65, R1, R2, R43 and R44 (0402) are under the adapter. 0402 parts
    are 0.35–0.55 mm tall, so they fit in the 1.0 mm gap. The adapter's B side has
    copper there, so keep them away from the plug bodies.
  - L3 (3 mm inductor): its courtyard touches the adapter outline, but the body
    stays about 0.4 mm clear.
  - Q7, R71–R73 and U15 (MASKROM inverter, RTC) are still parked off the board.

**Stack height**: LinHT top surface → adapter (1.0 mm gap + 1.0 mm board) → module
(about 3.2 mm) = about 5.2 mm. Check it against the C62 enclosure and the display.
The enclosure must also take the 7.6 mm longer board.

**Check before ordering**

- The library plug and receptacle footprints have Edge.Cuts slots of
  0.32–0.35 mm for the metal nails. Compare them with Molex's sales drawings; most
  fabs need ≥ 0.5 mm slots, or you can remove the slots and use the nails as SMD
  pads only.
- H5/H7 keepout radius 2.0 mm (an M2 screw head is 3.8 mm); check against the
  screws actually used.
- Keep the SAI1/SPI0 RF group short on LinHT and away from the 5 V contacts on J21.

## Software impact

The meta-linht Yocto layers, device tree and drivers are i.MX93-specific. RK3506 is
supported by Rockchip's SDK (Buildroot) and partly by mainline Linux. The SoM also
has 512 MB RAM instead of 2 GB, 8 GB eMMC instead of 32 GB, and 3x A7 @ 1.2 GHz
instead of 2x A55 @ 1.7 GHz, which matters for the GNU Radio DSP load.

## References

- Luckfox Core3506 wiki and downloads: https://wiki.luckfox.com/Core3506/ and
  https://github.com/LuckfoxTECH/Luckfox-Lyra-docs (pin definitions, footprint,
  Lyra Pi schematic, RK3506B datasheet)
- Micro Crystal RV-3028-C7 Application Manual
- TI TLV320AIC3100 datasheet (SLAS667C)
