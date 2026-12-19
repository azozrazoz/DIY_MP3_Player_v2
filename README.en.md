<p align="center">
  <img src="docs/images/hero_en.png" alt="MP3 Player v2 — STM32H7A3 + PCM5102A board" width="100%">
</p>

<p align="center">
  <a href="https://www.kicad.org/"><img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10.0-314CB0?logo=kicad&logoColor=white"></a>
  <img alt="MCU" src="https://img.shields.io/badge/MCU-STM32H7A3RGT6-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="DAC" src="https://img.shields.io/badge/DAC-PCM5102A-C8102E">
  <img alt="PCB" src="https://img.shields.io/badge/PCB-50%C3%9775%20mm%20%C2%B7%202%20layers-2F855A">
  <img alt="DRC" src="https://img.shields.io/badge/DRC-0%20errors-10B981">
  <img alt="Revision" src="https://img.shields.io/badge/rev-1-F59E0B">
</p>

<p align="center">
  <a href="README.md">Русский</a> · <b>English</b>
</p>

---

**MP3 Player v2** is a DIY pocket music player on a custom PCB. It reads music from a microSD card, decodes it on a Cortex‑M7 and feeds a 32‑bit PCM5102A DAC with a 2.1 Vrms line output on a 3.5 mm jack. A 0.96″ display sits on top, buttons on the sides, and USB‑C at the bottom handles charging and USB drive mode.

The first version was a breadboard build on a WeAct dev board with modules ([DIY_MP3_Player](https://github.com/azozrazoz/DIY_MP3_Player)). This one puts everything on a single 50 × 75 mm two‑layer board designed in KiCad 10: power, charging, battery protection, MCU, DAC and connectors.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🎧 Sound</h3>
      PCM5102A: 32‑bit, up to 384 kHz, 112 dB dynamic range, −93 dB THD+N. A dedicated low‑noise LDO feeds the analog side.
    </td>
    <td width="33%" valign="top">
      <h3>⚡ Power</h3>
      STM32H7A3: Cortex‑M7 up to 280 MHz, 1 MB flash, 1.4 MB RAM. Plenty of headroom for MP3, WAV and FLAC.
    </td>
    <td width="33%" valign="top">
      <h3>🔋 Battery</h3>
      3.7 V Li‑ion, TP4056 charging (~580 mA) from USB‑C, DW01A + FS8205A protection, battery level via ADC.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>💾 Storage</h3>
      microSD in 4‑bit SDMMC mode with card detect. USB drive mode over USB‑C is supported by the hardware.
    </td>
    <td valign="top">
      <h3>🖥 UI</h3>
      0.96″ ST7735 80×160 SPI display with PWM backlight. Prev · Play · Next · Mode buttons plus a BOOT button.
    </td>
    <td valign="top">
      <h3>🧰 Hackable</h3>
      SWD header for flashing and debugging, 2×10 header with 16 spare GPIOs.
    </td>
  </tr>
</table>

## The board

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/board_top.png" alt="Top side" width="92%"></td>
    <td align="center" width="50%"><img src="docs/images/board_bottom.png" alt="Bottom side" width="90%"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Top</b> — MCU, DAC, power, connectors</sub></td>
    <td align="center"><sub><b>Bottom</b> — battery connector, specs and the “高山流水” artwork</sub></td>
  </tr>
</table>

Renders come from the KiCad 10 3D viewer (ray tracing) using the files in this repository.

## Architecture

```mermaid
flowchart LR
    subgraph PWR["Power"]
        direction TB
        USB["USB-C · J1"]
        CHG["TP4056<br/>~580 mA charger"]
        BAT["Li-ion 3.7 V<br/>JST PH 2.0"]
        PROT["DW01A + FS8205A<br/>protection"]
        PATH["SS14 + AO3401A<br/>VSYS rail"]
        PSW["MSK12C02<br/>power switch"]
        LDO1["ME6211<br/>+3V3 digital"]
        LDO2["LP5907<br/>+3.3VA analog"]
    end

    MCU["STM32H7A3RGT6<br/>Cortex-M7 · 280 MHz"]
    ESD["USBLC6-2SC6<br/>ESD protection"]
    DAC["PCM5102A<br/>32-bit · 2.1 Vrms"]
    JACK["3.5 mm jack"]
    SD["microSD<br/>SDMMC 4-bit"]
    LCD["ST7735 0.96″<br/>80×160"]
    BTN["Buttons<br/>Prev · Play · Next · Mode"]
    SWD["SWD · J6"]

    USB -->|VBUS| CHG --> BAT
    PROT --- BAT
    USB -->|VBUS| PATH
    BAT --> PATH
    PATH -->|VSYS| LDO1 & LDO2
    PSW -.->|EN| LDO1 & LDO2
    LDO1 --> MCU
    LDO2 --> DAC
    USB <-->|D+ / D−| ESD <--> MCU
    MCU -->|I2S2| DAC --> JACK
    MCU <-->|SDMMC1| SD
    MCU -->|SPI1 + PWM| LCD
    BTN --> MCU
    SWD <--> MCU
```

The power switch doesn't carry battery current — it only drives the regulators' EN lines. With USB plugged in, the system runs from VBUS through the SS14 diode while the AO3401A P‑MOSFET disconnects the battery from VSYS.

## Specifications

| | |
|---|---|
| **MCU** | STM32H7A3RGT6, Arm Cortex‑M7 up to 280 MHz, 1 MB flash, 1.4 MB RAM, LQFP‑64 |
| **DAC** | PCM5102A: 2 channels, 16/24/32‑bit, 8–384 kHz, I2S |
| **Audio** | 112 dB dynamic range · 112 dB SNR · −93 dB THD+N |
| **Output** | 2.1 Vrms line level, 3.5 mm stereo jack |
| **Storage** | microSD, 4‑bit SDMMC, card detect |
| **Display** | 0.96″ ST7735, 80×160, SPI, PWM backlight (module on header J5) |
| **Controls** | 4 buttons (Prev, Play, Next, Mode) + BOOT, slide power switch |
| **USB** | USB‑C, USB 2.0 Full‑Speed (12 Mbit/s): charging and USB drive mode, USBLC6‑2SC6 ESD protection |
| **Battery** | 3.7 V Li‑ion, JST PH 2.0, TP4056 charger ~580 mA |
| **Protection** | overcharge, over‑discharge, short circuit (DW01A + FS8205A); software cut‑off at ~3.4 V |
| **Supply** | 3.3 V ME6211 (digital) + separate low‑noise 3.3 V LP5907 (DAC) |
| **PCB** | 50 × 75 mm, 2 layers, 1.6 mm, 89 components |

## Pinout

<details open>
<summary><b>STM32H7A3RGT6 (U5)</b></summary>

| Function | Signal | MCU pin | Pin # | Notes |
|---|---|---|:-:|---|
| **Audio** | I2S_BCK | PB10 · I2S2_CK | 29 | |
| | I2S_LRCK | PB12 · I2S2_WS | 33 | |
| | I2S_DIN | PB15 · I2S2_SDO | 36 | no MCLK: PCM5102A derives its clock from BCK |
| | DAC_XSMT | PB14 | 35 | 0 = mute |
| **microSD** | SD_D0 | PB13 · SDMMC1_D0 | 34 | |
| | SD_D1…D3 | PC9, PC10, PC11 | 39, 51, 52 | |
| | SD_CLK / SD_CMD | PC12 / PD2 | 53 / 54 | |
| | SD_DET | PC13 | 2 | card inserted |
| **Display** | LCD_SCL / LCD_SDA | PA5 / PA7 · SPI1 | 21 / 23 | |
| | LCD_CS / LCD_DC / LCD_RES | PA4 / PA6 / PC4 | 20 / 22 / 24 | |
| | LCD_BLK | PB0 · TIM3_CH3 | 26 | backlight PWM |
| **Buttons** | Prev / Play / Next / Mode | PA0 / PA1 / PA2 / PA3 | 14–17 | to GND, PA0 can wake the MCU |
| **USB** | USB_DM / USB_DP | PA11 / PA12 | 43 / 44 | OTG_HS with internal FS PHY |
| **Sensing** | VBUS_DET | PA9 | 41 | divider from VBUS |
| | VBAT_ADC | PC0 | 8 | 100k/100k divider from the battery |
| **System** | LED_STATUS | PA8 | 40 | green LED3 |
| | SWDIO / SWCLK | PA13 / PA14 | 45 / 49 | header J6 |
| | BOOT0 / NRST | — | 60 / 7 | hold SW6 at power‑up → ST bootloader |
| | HSE | PH0 / PH1 | 5 / 6 | 25 MHz crystal |

</details>

<details>
<summary><b>Headers J5 · J6 · J7</b></summary>

**J5 — display (1×8 socket)**

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| GND | +3V3 | SCL | SDA | RES | DC | CS | BLK |

**J6 — SWD (1×5)**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| +3V3 | SWDIO | SWCLK | NRST | GND |

**J7 — spare GPIO (2×10)**

| Even | | Odd |
|:-:|:-:|:-:|
| 2 · PB6 | | 1 · +3V3 |
| 4 · PB8 | | 3 · PB7 |
| 6 · PB3 | | 5 · PB9 |
| 8 · PB5 | | 7 · PB4 |
| 10 · PA10 | | 9 · PA15 |
| 12 · PB2 | | 11 · PB1 |
| 14 · PC2 | | 13 · PC1 |
| 16 · PC5 | | 15 · PC3 |
| 18 · PC7 | | 17 · PC6 |
| 20 · GND | | 19 · GND |

</details>

## Schematic

Five sheets (labels are in Russian). Full PDF: [`docs/schematic/mp3_player_schematic.pdf`](docs/schematic/mp3_player_schematic.pdf).

| Sheet | Contents |
|---|---|
| [1 · Charging & protection](docs/schematic/1_charger.svg) | USB‑C, TP4056, DW01A + FS8205A, charge LEDs |
| [2 · Power](docs/schematic/2_power.svg) | VSYS rail, power switch, ME6211 and LP5907 |
| [3 · MCU](docs/schematic/3_mcu.svg) | STM32H7A3, crystal, decoupling, buttons, USB ESD |
| [4 · DAC](docs/schematic/4_audio.svg) | PCM5102A and headphone output |
| [5 · I/O](docs/schematic/5_io.svg) | microSD, display, SWD, spare pins |

<details>
<summary>MCU sheet preview</summary>
<br>
<img src="docs/schematic/3_mcu.svg" alt="Sheet 3 — MCU" width="100%">
</details>

## Layout

| Parameter | Value |
|---|---|
| Size | 50 × 75 mm, rounded corners, 4 × M2 holes |
| Layers | 2 (F.Cu, B.Cu), stitched GND pours on both |
| Components | 89 (+4 mounting holes), 384 pads |
| Routing | 1170 segments, 179 vias 0.6/0.3 mm, 90 nets |
| Clearance | 0.2 mm, copper to edge 0.3 mm |

**Net classes**

| Class | Nets | Track width |
|---|---|---|
| Power | VBUS, VSYS, +BATT, BATT_N | 0.4 mm |
| Power3V3 | +3V3, +3.3VA | 0.3 mm |
| USB | USB_DP, USB_DM | 0.25 mm |
| Default | everything else | 0.2 mm |

> [!NOTE]
> **KiCad 10.0.5 DRC: 0 errors, 0 unconnected items, no schematic mismatches** (apart from the 4 mounting holes, which aren't in the schematic by design). 216 warnings remain: 199 silkscreen overlaps (mostly the artwork and text on the back), 16 silkscreen near edges/pads and text size, and 1 dangling 9 µm track stub on BOOT0. Full report: [`production/drc_report.rpt`](production/drc_report.rpt).

## Ordering from JLCPCB

Everything is in [`production/`](production):

1. **PCB** — upload [`mp3_player_gerber.zip`](production/mp3_player_gerber.zip) (Gerber X2 + Excellon drill). 2 layers, 1.6 mm, 50 × 75 mm.
2. **Assembly (PCBA)** — [`BOM_JLCPCB.csv`](production/assembly/BOM_JLCPCB.csv) and [`CPL_JLCPCB.csv`](production/assembly/CPL_JLCPCB.csv). LCSC part numbers live in the `LCSC` field of every schematic symbol.
3. Check part rotations in the JLCPCB preview — some packages (SOT‑23, LQFP, connectors) are rotated differently from the KiCad library.
4. Headers J5, J6, J7, the battery and the display module are hand‑soldered.

> [!WARNING]
> **Check before ordering:**
> - **Buttons SW2–SW6.** The schematic lists LCSC `C318884` (TS‑1187A SMD button), but the footprint is an angled THT PTS645. Pick a part that matches the footprint, or change one of them.
> - **Display module pin order** on J5 (it varies between ST7735 sellers) and **battery connector polarity** on J2.
> - **STM32H7A3RGT6 stock on LCSC.** Pin‑compatible alternatives: STM32H7A3RIT6 and STM32H7B0RBT6 (the latter has 128 KB flash).
> - The `REF**` labels of the mounting holes end up on the silkscreen — hide them if you don't want them.

## Firmware

Firmware for the first version (WeAct STM32H743) lives in [**DIY_MP3_Player**](https://github.com/azozrazoz/DIY_MP3_Player): FatFs + minimp3, DMA‑driven I2S, display, playlist. To run it on this board:

- in CubeMX pick STM32H7A3RGTx, LDO supply, 25 MHz HSE, PLL3 for the audio clock;
- move I2S2 CK to **PB10**, SDMMC1 D0 to **PB13**, card detect to **PC13**;
- read the battery on **PC0** via ADC1/ADC2 (no ADC3 in this package);
- switch USB to USB_OTG_HS with the internal FS PHY (PA11/PA12) — this changes `usbd_conf.c`;
- buttons on **PA0–PA3**, display on **SPI1** (PA5/PA7, CS PA4, DC PA6, RES PC4, BLK PB0), XSMT **PB14**, VBUS_DET **PA9**, LED **PA8**;
- shut down at ~3.4 V battery.

Flash with an ST‑Link over SWD (J6) or via the ST bootloader over USB: hold BOOT (SW6) while powering on.

## Repository layout

```text
.
├── hardware/                 # KiCad 10 project — open mp3_player.kicad_pro
│   ├── mp3_player.kicad_pro
│   ├── mp3_player.kicad_sch  # root sheet
│   ├── charger · power · mcu · audio · io .kicad_sch
│   ├── mp3_player.kicad_pcb
│   ├── mp3_player.kicad_dru  # custom DRC rules
│   └── mp3.kicad_sym         # project symbols
├── production/
│   ├── mp3_player_gerber.zip # everything the fab needs
│   ├── gerber/               # Gerber X2 + Excellon
│   ├── assembly/             # JLCPCB BOM & CPL, raw KiCad .pos
│   └── drc_report.rpt
└── docs/
    ├── schematic/            # PDF + per-sheet SVG
    ├── images/               # board renders
    └── research/             # notes: AG32 MCU alternative
```

## Status

- [x] Schematic (5 sheets)
- [x] Layout, pours, DRC clean
- [x] Gerber, BOM and CPL for JLCPCB
- [ ] Fabrication and assembly of rev 1
- [ ] Firmware port from H743 to H7A3
- [ ] Enclosure

There's also a fallback in case STM32H7A3 is out of stock — a study of switching to the RISC‑V AG32VF303 with I2S in its FPGA fabric: [`docs/research/ag32-alternative.md`](docs/research/ag32-alternative.md) (in Russian).

---

<p align="center">
  <sub>高山流水 · Powered by Doshan</sub>
</p>
