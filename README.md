<p align="center">
  <img src="docs/images/hero.png" alt="MP3 Player v2 — плата на STM32H7A3 и PCM5102A" width="100%">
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
  <b>Русский</b> · <a href="README.en.md">English</a>
</p>

---

**MP3 Player v2** — самодельный карманный плеер на своей плате. Он читает музыку с microSD, декодирует её на Cortex‑M7 и отдаёт звук в 32‑битный ЦАП PCM5102A с линейным выходом 2.1 Vrms на гнездо 3.5 мм. Сверху стоит экран 0.96″, по бокам — кнопки, снизу — USB‑C для зарядки и режима USB‑накопителя.

Первая версия жила на макетной плате WeAct с модулями ([DIY_MP3_Player](https://github.com/azozrazoz/DIY_MP3_Player)). Здесь всё собрано на одной двухслойной плате 50 × 75 мм в KiCad 10: питание, зарядка, защита аккумулятора, МК, ЦАП и разъёмы.

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🎧 Звук</h3>
      PCM5102A: 32 бит, до 384 кГц, динамический диапазон 112 дБ, THD+N −93 дБ. Отдельный малошумящий LDO для аналоговой части.
    </td>
    <td width="33%" valign="top">
      <h3>⚡ Мощность</h3>
      STM32H7A3: Cortex‑M7 до 280 МГц, 1 МБ flash и 1.4 МБ RAM. Хватает на MP3, WAV и FLAC с запасом.
    </td>
    <td width="33%" valign="top">
      <h3>🔋 Автономность</h3>
      Li‑ion 3.7 В, зарядка TP4056 (~580 мА) от USB‑C, защита DW01A + FS8205A, контроль заряда через АЦП.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>💾 Музыка</h3>
      microSD в 4‑битном режиме SDMMC с детектом карты. По USB‑C предусмотрен режим USB‑накопителя.
    </td>
    <td valign="top">
      <h3>🖥 Интерфейс</h3>
      Экран ST7735 0.96″ 80×160 по SPI с ШИМ подсветки. Кнопки Prev · Play · Next · Mode и отдельная BOOT.
    </td>
    <td valign="top">
      <h3>🧰 Для доработок</h3>
      Разъём SWD для прошивки и отладки, гребёнка 2×10 с 16 свободными GPIO.
    </td>
  </tr>
</table>

## Плата

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/board_top.png" alt="Плата сверху" width="92%"></td>
    <td align="center" width="50%"><img src="docs/images/board_bottom.png" alt="Плата снизу" width="90%"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Лицевая сторона</b> — МК, ЦАП, питание, разъёмы</sub></td>
    <td align="center"><sub><b>Обратная сторона</b> — разъём аккумулятора, характеристики и арт «高山流水»</sub></td>
  </tr>
</table>

Рендеры сделаны в 3D‑просмотрщике KiCad 10 (трассировка лучей) из файлов этого репозитория.

## Архитектура

```mermaid
flowchart LR
    subgraph PWR["Питание"]
        direction TB
        USB["USB-C · J1"]
        CHG["TP4056<br/>зарядка ~580 мА"]
        BAT["Li-ion 3.7 В<br/>JST PH 2.0"]
        PROT["DW01A + FS8205A<br/>защита"]
        PATH["SS14 + AO3401A<br/>шина VSYS"]
        PSW["MSK12C02<br/>выключатель"]
        LDO1["ME6211<br/>+3V3 цифра"]
        LDO2["LP5907<br/>+3.3VA аналог"]
    end

    MCU["STM32H7A3RGT6<br/>Cortex-M7 · 280 МГц"]
    ESD["USBLC6-2SC6<br/>защита ESD"]
    DAC["PCM5102A<br/>32 бит · 2.1 Vrms"]
    JACK["Гнездо 3.5 мм"]
    SD["microSD<br/>SDMMC 4-bit"]
    LCD["ST7735 0.96″<br/>80×160"]
    BTN["Кнопки<br/>Prev · Play · Next · Mode"]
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

Выключатель коммутирует не ток аккумулятора, а только линии EN стабилизаторов. Когда USB подключён, система питается от VBUS через диод SS14, а P‑MOSFET AO3401A отключает аккумулятор от шины VSYS.

## Характеристики

| | |
|---|---|
| **Процессор** | STM32H7A3RGT6, Arm Cortex‑M7 до 280 МГц, 1 МБ flash, 1.4 МБ RAM, LQFP‑64 |
| **ЦАП** | PCM5102A: 2 канала, 16/24/32 бит, 8–384 кГц, I2S |
| **Качество** | динамический диапазон 112 дБ · SNR 112 дБ · THD+N −93 дБ |
| **Выход** | 2.1 Vrms, линейный уровень, стерео‑гнездо 3.5 мм |
| **Носитель** | microSD, 4‑битный SDMMC, детект карты |
| **Экран** | 0.96″ ST7735, 80×160, SPI, подсветка с ШИМ (модуль на гребёнке J5) |
| **Управление** | 4 кнопки (Prev, Play, Next, Mode) + BOOT, движковый выключатель питания |
| **USB** | USB‑C, USB 2.0 Full‑Speed (12 Мбит/с): зарядка и режим USB‑накопителя, ESD‑защита USBLC6‑2SC6 |
| **Аккумулятор** | Li‑ion 3.7 В, разъём JST PH 2.0, зарядка TP4056 ~580 мА |
| **Защита** | перезаряд, переразряд, КЗ (DW01A + FS8205A); программное отключение при ~3.4 В |
| **Питание** | 3.3 В ME6211 (цифра) + отдельный малошумящий 3.3 В LP5907 (ЦАП) |
| **Плата** | 50 × 75 мм, 2 слоя, 1.6 мм, 89 компонентов |

## Распиновка

<details open>
<summary><b>STM32H7A3RGT6 (U5)</b> — какие выводы что делают</summary>

| Функция | Сигнал | Вывод МК | Ножка | Примечание |
|---|---|---|:-:|---|
| **Звук** | I2S_BCK | PB10 · I2S2_CK | 29 | |
| | I2S_LRCK | PB12 · I2S2_WS | 33 | |
| | I2S_DIN | PB15 · I2S2_SDO | 36 | MCLK не нужен: PCM5102A берёт такт из BCK |
| | DAC_XSMT | PB14 | 35 | 0 — тишина |
| **microSD** | SD_D0 | PB13 · SDMMC1_D0 | 34 | |
| | SD_D1…D3 | PC9, PC10, PC11 | 39, 51, 52 | |
| | SD_CLK / SD_CMD | PC12 / PD2 | 53 / 54 | |
| | SD_DET | PC13 | 2 | карта вставлена |
| **Экран** | LCD_SCL / LCD_SDA | PA5 / PA7 · SPI1 | 21 / 23 | |
| | LCD_CS / LCD_DC / LCD_RES | PA4 / PA6 / PC4 | 20 / 22 / 24 | |
| | LCD_BLK | PB0 · TIM3_CH3 | 26 | ШИМ подсветки |
| **Кнопки** | Prev / Play / Next / Mode | PA0 / PA1 / PA2 / PA3 | 14–17 | на GND, PA0 может будить МК |
| **USB** | USB_DM / USB_DP | PA11 / PA12 | 43 / 44 | OTG_HS со встроенным FS PHY |
| **Измерения** | VBUS_DET | PA9 | 41 | делитель от VBUS |
| | VBAT_ADC | PC0 | 8 | делитель 100k/100k от аккумулятора |
| **Служебные** | LED_STATUS | PA8 | 40 | зелёный светодиод LED3 |
| | SWDIO / SWCLK | PA13 / PA14 | 45 / 49 | разъём J6 |
| | BOOT0 / NRST | — | 60 / 7 | SW6 при включении → загрузчик ST |
| | HSE | PH0 / PH1 | 5 / 6 | кварц 25 МГц |

</details>

<details>
<summary><b>Разъёмы J5 · J6 · J7</b></summary>

**J5 — экран (гнездо 1×8)**

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| GND | +3V3 | SCL | SDA | RES | DC | CS | BLK |

**J6 — SWD (1×5)**

| 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| +3V3 | SWDIO | SWCLK | NRST | GND |

**J7 — свободные GPIO (2×10)**

| Чётные | | Нечётные |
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

## Схема

Схема разбита на 5 листов. Полная версия в PDF — [`docs/schematic/mp3_player_schematic.pdf`](docs/schematic/mp3_player_schematic.pdf).

| Лист | Что внутри |
|---|---|
| [1 · Зарядка и защита](docs/schematic/1_charger.svg) | USB‑C, TP4056, DW01A + FS8205A, светодиоды заряда |
| [2 · Питание](docs/schematic/2_power.svg) | шина VSYS, выключатель, ME6211 и LP5907 |
| [3 · Микроконтроллер](docs/schematic/3_mcu.svg) | STM32H7A3, кварц, развязка, кнопки, USB ESD |
| [4 · ЦАП](docs/schematic/4_audio.svg) | PCM5102A и выход на наушники |
| [5 · Периферия](docs/schematic/5_io.svg) | microSD, экран, SWD, свободные выводы |

<details>
<summary>Предпросмотр листа с микроконтроллером</summary>
<br>
<img src="docs/schematic/3_mcu.svg" alt="Лист 3 — микроконтроллер" width="100%">
</details>

## Разводка

| Параметр | Значение |
|---|---|
| Размер | 50 × 75 мм, скруглённые углы, 4 отверстия M2 |
| Слои | 2 (F.Cu, B.Cu), заливка GND на обоих слоях со сшивкой |
| Компоненты | 89 (+4 монтажных отверстия), 384 площадки |
| Трассировка | 1170 сегментов, 179 переходных 0.6/0.3 мм, 90 цепей |
| Зазор | 0.2 мм, до края меди 0.3 мм |

**Классы цепей**

| Класс | Цепи | Ширина дорожки |
|---|---|---|
| Power | VBUS, VSYS, +BATT, BATT_N | 0.4 мм |
| Power3V3 | +3V3, +3.3VA | 0.3 мм |
| USB | USB_DP, USB_DM | 0.25 мм |
| Default | всё остальное | 0.2 мм |

> [!NOTE]
> **DRC в KiCad 10.0.5: 0 ошибок, 0 неразведённых соединений, расхождений со схемой нет** (кроме 4 монтажных отверстий, которых в схеме и не должно быть). Осталось 216 предупреждений: 199 — наложения шелкографии (в основном арт и текст на обороте), 16 — шелкография у края и на площадках и размер текста, 1 — висящий кусочек дорожки BOOT0 длиной 9 мкм. Полный отчёт — [`production/drc_report.rpt`](production/drc_report.rpt).

## Заказ на JLCPCB

Все файлы для заказа лежат в [`production/`](production):

1. **Плата** — загрузить [`mp3_player_gerber.zip`](production/mp3_player_gerber.zip) (Gerber X2 + сверловка Excellon). 2 слоя, 1.6 мм, 50 × 75 мм.
2. **Монтаж (PCBA)** — [`BOM_JLCPCB.csv`](production/assembly/BOM_JLCPCB.csv) и [`CPL_JLCPCB.csv`](production/assembly/CPL_JLCPCB.csv). Номера LCSC уже прописаны в поле `LCSC` у символов схемы.
3. В предпросмотре JLCPCB проверить повороты деталей — у части корпусов (SOT‑23, LQFP, разъёмы) их поворот отличается от библиотеки KiCad.
4. Гребёнки J5, J6, J7, аккумулятор и модуль экрана — отдельно, паяются руками.

> [!WARNING]
> **Перед заказом проверить:**
> - **Кнопки SW2–SW6.** В схеме у них LCSC `C318884` (SMD‑кнопка TS‑1187A), а посадочное место — угловая THT‑кнопка PTS645. Нужно выбрать деталь, которая подходит под посадочное место, или поменять одно из двух.
> - **Порядок выводов модуля экрана** на J5 (у разных продавцов ST7735 он разный) и **полярность разъёма аккумулятора** J2.
> - **Наличие STM32H7A3RGT6 на LCSC.** Если нет — подходят по выводам STM32H7A3RIT6 и STM32H7B0RBT6 (у последнего 128 КБ flash).
> - Обозначения `REF**` у монтажных отверстий попадут на шелкографию — их можно скрыть.

## Прошивка

Прошивка для первой версии на WeAct STM32H743 — в репозитории [**DIY_MP3_Player**](https://github.com/azozrazoz/DIY_MP3_Player): FatFs + minimp3, I2S через DMA, экран, плейлист. Чтобы она заработала на этой плате, нужно:

- в CubeMX выбрать STM32H7A3RGTx, питание LDO, HSE 25 МГц, PLL3 для аудиотакта;
- I2S2 CK перенести на **PB10**, SDMMC1 D0 — на **PB13**, детект карты — **PC13**;
- аккумулятор мерить на **PC0** через ADC1/ADC2 (ADC3 в этом корпусе нет);
- USB перевести на USB_OTG_HS со встроенным FS PHY (PA11/PA12) — меняется `usbd_conf.c`;
- кнопки **PA0–PA3**, экран **SPI1** (PA5/PA7, CS PA4, DC PA6, RES PC4, BLK PB0), XSMT **PB14**, VBUS_DET **PA9**, LED **PA8**;
- выключаться при ~3.4 В на аккумуляторе.

Прошивать через ST‑Link по SWD (J6) или через встроенный загрузчик ST по USB: зажать BOOT (SW6) и включить плеер.

## Структура репозитория

```text
.
├── hardware/                 # проект KiCad 10 — открывать mp3_player.kicad_pro
│   ├── mp3_player.kicad_pro
│   ├── mp3_player.kicad_sch  # корневой лист
│   ├── charger · power · mcu · audio · io .kicad_sch
│   ├── mp3_player.kicad_pcb
│   ├── mp3_player.kicad_dru  # собственные правила DRC
│   └── mp3.kicad_sym         # символы проекта
├── production/
│   ├── mp3_player_gerber.zip # всё для изготовления платы
│   ├── gerber/               # Gerber X2 + Excellon
│   ├── assembly/             # BOM и CPL для JLCPCB, исходный .pos из KiCad
│   └── drc_report.rpt
└── docs/
    ├── schematic/            # схема: PDF и SVG по листам
    ├── images/               # рендеры платы
    └── research/             # заметки: замена МК на AG32
```

## Статус

- [x] Схема (5 листов)
- [x] Разводка, заливки, DRC без ошибок
- [x] Gerber, BOM и CPL для JLCPCB
- [ ] Изготовление и сборка rev 1
- [ ] Перенос прошивки с H743 на H7A3
- [ ] Корпус

Есть и запасной вариант на случай дефицита STM32H7A3 — оценка замены на RISC‑V AG32VF303 с I2S в ПЛИС: [`docs/research/ag32-alternative.md`](docs/research/ag32-alternative.md).

---

<p align="center">
  <sub>高山流水 · Powered by Doshan</sub>
</p>
