# STM32 Retro RPG Game Engine

A bare-metal/HAL C turn-based RPG game engine built from scratch for the **STM32F103C8T6** (ARM Cortex-M3, **20 KB SRAM / 64 KB Flash**), featuring a **4-layer modular firmware architecture**, **Dual SPI** hardware orchestration (**ST7789** color TFT display + **MFRC522** RFID card reader), and custom UI rendering.

---

## Architecture Overview

To keep hardware drivers completely decoupled from game logic and UI rendering, the firmware is structured into 4 strict layers:

```text
RPG-GAME/
├── app/                   # Application entry & player roster data (user.c)
├── service/               # UI rendering & menu composition (ui.c / ui.h)
├── common/                # Game domain entities & turn-based logic
│   ├── battle/            # Turn-based combat loop & turn resolution
│   ├── campaign/          # Stage & campaign progression
│   ├── monster/           # Enemy stats & definitions
│   ├── player/            # Hero attributes, stats & state updates
│   └── definition.h, user.h
├── hal/                   # Hardware Abstraction Layer over STM32 HAL
│   ├── lcd.c / lcd.h      # High-level TFT drawing primitives over ST7789
│   ├── rfid.c / rfid.h    # RFID user/save-profile card interface
│   ├── button.c / button_config.h  # 4-way debounced physical button inputs
│   └── led.c / led.h      # Status LED driver
└── Core/                  # STM32CubeMX init, ISRs & low-level st7789/rc522 drivers
```

---

## Hardware & STM32F103C8T6 Pinout

| Peripheral | Bus / Interface | STM32 Pins | Notes |
|---|---|---|---|
| **ST7789 Color TFT LCD** | `SPI1` (18 Mbps) | `PA5` (`SCK`), `PA7` (`MOSI`), `PA4` (`CS`), `PB0` (`DC`), `PB1` (`RST`) | Embedded GUI & sprite/text rendering |
| **MFRC522 RFID Reader** | `SPI2` (18 Mbps) | `PB13` (`SCK`), `PB14` (`MISO`), `PB15` (`MOSI`), `PB12` (`CS`), `PB11` (`RST`) | Player/profile RFID card authentication |
| **Navigation Buttons** | `GPIO_Input` | `PA11` (Up), `PA10` (Down), `PA15` (Select), `PB3` (Back) | Physical 4-button menu & combat control |
| **Debug / Clock** | `SWD` / `HSE` | `PA13` (`SWDIO`), `PA14` (`SWCLK`), `PD0/PD1` (`OSC`) | Flash & live debug via ST-Link |

---

## Build & Flash

1. Open `MDK-ARM/` project in **Keil MDK-ARM V5** (or inspect/regenerate peripherals via `rpg_game.ioc` in **STM32CubeMX**).
2. Build targeting `STM32F103C8Tx` (`ARM Compiler`).
3. Flash via **SWD** (`ST-Link V2`) and connect the ST7789 TFT LCD (`SPI1`) and MFRC522 RFID reader (`SPI2`) per the pinout table above.
