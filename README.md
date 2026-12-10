# 🐍 JDAKE Snake Game

Welcome to **JDAKE Snake Game!**

JDAKE is a feature-packed hardware-based Snake game developed by **Jaycharan Dheekshadh**.

The project originally started with the **Arduino Mega 2560 and SSD1306 OLED display** and has now expanded to the ESP32 platform with two separately maintained display editions.

JDAKE V1.4 ULTRA expands the game to **11 game modes**, introduces **Adaptive Boss AI**, adds an **on-demand offline Wi-Fi Leaderboard**, and builds on the five-world, five-stage Boss Rush, and Season 2 Ranked systems.

Any bugs or issues? Report them in the **Issues** section!

---

## 🎮 Features

- 4 difficulty levels: Easy, Normal, Hard and Extreme
- 11 game modes (including 6 new V1.4 ULTRA modes)
- 5 unique game worlds
- World-specific obstacles and Adaptive Boss AI encounters
- 5-stage Boss Rush
- Champion Tournament (Ranked)
- 20 ranked levels
- Season-based ranked progression
- Ranked Record Book and season archives
- On-demand Wi-Fi Local Account Leaderboard (`JDAKE-ARCADE` hotspot)
- Player accounts (up to 6 accounts)
- Achievements and survival medals
- Daily challenges and rewards
- Snake skins and accessories
- Secret quests
- Player Titles
- Player XP and level progression
- Player Showcase
- Save & Resume for eligible game modes
- Run Recap and statistics
- Hardware Diagnostics
- 5 Custom Startup Screens
- Ranked protection and 2-hour active inactivity decay
- EEPROM-compatible local save system
- Display themes and customization
- Tutorial and settings menus

---

## 🖥️ Supported Editions

JDAKE V1.4 ULTRA supports two separate ESP32 display editions.

### 1. OLED Edition

- ESP32 Dev Module / ESP32-WROOM
- 128×64 SSD1306 OLED display
- HW-504 joystick
- Monochrome OLED interface
- OLED-specific display rendering and themes
- Custom startup screen options
- OLED-specific diagnostics

### 2. TFT Edition

- ESP32 Dev Module / ESP32-WROOM
- 1.9-inch ST7789 TFT display
- 170×320 native resolution
- Landscape runtime: 320×170 (streamed via a 640-byte scanline buffer)
- HW-504 joystick
- Full-colour RGB565 graphics
- Colour-coded standard, mid and premium food
- Distinct power-up colours
- World-specific visual environments
- Shield-specific protective barrier around the snake's head
- TFT-specific rendering and diagnostics

**Important:** The OLED and TFT editions are maintained separately. Each has its own sketch, display driver, wiring configuration and display interface.

---

## 🌿 GitHub Development Branches

JDAKE uses separate branches for its two display editions.

| Branch | Edition |
|---|---|
| `oled-edition` | ESP32 + SSD1306 OLED |
| `tft-edition` | ESP32 + ST7789 TFT |

Display-specific development is maintained in its respective branch to keep both editions independent.

---

## 🌍 Game Worlds

JDAKE features **five unique worlds**.

1. **Jungle Ruins** – Explore the ancient jungle.
2. **Desert** – Survive the scorching desert.
3. **Neon City** – Enter a futuristic neon environment.
4. **Space** – Take the snake beyond Earth!
5. **Abyssal Depths** – Explore a mysterious underwater environment.

Each world features its own environment, obstacles and Adaptive Boss AI encounter.

### World Unlock Progression

| World | Unlock Requirement |
|---|---|
| Jungle Ruins | Always available |
| Desert | 100 foods |
| Neon City | Normal difficulty clear |
| Space | Hard difficulty clear |
| Abyssal Depths | Clear the original four worlds |

### 🌊 World 5 – Abyssal Depths

Abyssal Depths is the fifth world in the expanded world system.

It features:
- Underwater-themed environments
- Abyssal obstacles and hazards
- Distinct environmental visuals
- The Abyssal Leviathan boss

The Abyssal Leviathan has **20 HP**, compared with the original four world bosses, which have 8 HP each.

---

## 🎮 Game Modes

JDAKE V1.4 ULTRA includes **11 game modes**:

### Core Modes
- **Normal Mode** – Classic Snake gameplay.
- **World Mode** – Explore all five worlds, overcome obstacles and defeat bosses.
- **Endless Mode** – Continue playing and aim for high scores.
- **Champion Tournament** – Compete through the Ranked progression system.
- **Boss Rush** – Challenge all five world bosses in a continuous sequence.

### V1.4 ULTRA Special Modes
- **Rival Snake** – Race an AI rival snake to 50 points for the same food, or force it to crash.
- **Blackout Mode** – Navigate the arena with only a small circular light radius around the snake's head.
- **Enemy Wave** – Survive 10 escalating waves of up to 3 AI enemy snakes (**Scout**, **Hunter**, and **Blocker**).
- **Infection Mode** – Collect 8 foods within 60 seconds before the infection spreads from tail to head.
- **Last Seconds** – Start with 30 seconds on the clock; each food adds +2 seconds (capped at 45 seconds).
- **Starvation Mode** – Start at 6 segments and lose 1 tail segment every 4 seconds unless you eat to reset the hunger timer.

### ⚔️ Boss Rush – Five Stages

Boss Rush includes all five worlds with **Adaptive Boss AI** that tracks your recent movement patterns to counter dominant routes.

| Stage | Boss |
|---|---|
| 1/5 | Jungle Boss |
| 2/5 | Desert Boss |
| 3/5 | Neon Boss |
| 4/5 | Space Boss |
| 5/5 | Abyssal Leviathan |

Boss Rush features:
- Five consecutive boss encounters
- 3 starting lives
- Adaptive boss attack patterns
- Increasing attack intensity
- Final boss with 20 HP
- First-clear exclusive RUSH CROWN reward

The original four bosses retain 8 HP each. Abyssal Leviathan has 20 HP.

**Boss Rush and World Mode are separate game modes.** Abyssal Depths is also accessible independently through World Mode.

---

## 📶 Wi-Fi Local Account Leaderboard

JDAKE V1.4 ULTRA introduces an on-demand **ESP32 SoftAP Web Leaderboard** that works completely offline—no router or internet connection required.

- Open **Settings → WiFi Leaderboard** to start the hotspot.
- Connect any phone or laptop to the Wi-Fi network **`JDAKE-ARCADE`**.
- Open **`http://192.168.4.1`** in a web browser.
- View live sorted tables for **Champion Tournament (JRP, Rank, Round)** and **Best Easy, Normal, Hard, and Extreme** scores across all local accounts.
- Press the joystick button to stop the server and turn Wi-Fi off.

---

## 🏆 Ranked System

The Champion Tournament features a competitive progression system using JRP (JDAKE Ranked Points).

- 20 ranked levels
- Rank promotion and demotion
- Rank-specific icons and animations
- Ranked protection through the JRP Shield (below Gold I)
- Ranked inactivity and Elo decay (2-hour active timer with a 15-minute warning for Gold I and above)
- Seasonal progression and rewards
- Season 2 peak-rank tracking
- Ranked Record Book

The Ranked Record Book tracks important competitive statistics, including:
- Season peak JRP
- Total Ranked wins
- Best win streak
- Current win streak
- Ranked failures

Players can compete to reach the highest rank: **ARCHNEMESIS**.

---

## 👑 Player Titles

The Player Titles system allows players to unlock and equip titles based on their achievements and progression.

Titles are unlocked automatically when their requirements are met.

Players can manage their collection and manually equip or unequip titles through Account Settings.

Special seasonal titles are also part of the progression system.

---

## 🐍 Snake Garage

The Snake Garage allows players to customize their snake using available skins and accessories.

Available customization includes:
- Classic
- Dotted
- Outline
- Flame
- Frost
- Toxic
- Champion
- Phantom
- World Master
- Golden

Some cosmetic items are connected to achievements, progression requirements and daily challenges.

---

## 📅 Daily Challenges

Daily challenges provide new objectives for players to complete.

Completing tasks can unlock temporary cosmetic rewards and special skins.

Daily challenges include food collection, power-up collection and combo-related objectives.

---

## 👤 Accounts

JDAKE supports up to **6 local player accounts**.

Each account has its own supported progression and saved data.

Account features include:

- Sign up and log in
- Display name management
- Password management
- Individual player progression
- Saved XP and achievements
- Account-specific cosmetics
- Account-specific Player Titles
- Individual Ranked progression
- Saved startup screen preferences

---

## 🧑 Player Showcase

The Player Showcase provides an overview of the active player's profile.

It displays:
- Player display name
- Username
- Player ID
- Player level
- XP progression
- Equipped title
- Equipped snake skin
- Equipped accessory
- Achievement completion
- World completion progress

This provides a convenient way to view player progression.

---

## 💾 Save & Resume

JDAKE includes a Save & Resume system for eligible runs.

Eligible game modes:
- Normal Mode
- Endless Mode

Players can pause an eligible run and select **SAVE & QUIT**.

A saved run can subsequently be restored using **CONTINUE RUN**.

The system stores core run information, including:
- Snake position and length
- Score and level
- Food position
- Difficulty
- Combo information
- Power-ups collected
- Active play time

Practice runs, Ranked runs, World Mode, Boss Rush, and V1.4 special modes are not eligible for Save & Resume.

Suspended-run records are account-specific and checksum-verified. A checkpoint is consumed after a successful resume to prevent repeatedly restoring the same saved run.

---

## 📊 Run Recap

The Run Recap system records information about the player's last completed run.

It includes:
- Game mode
- Difficulty
- Final score
- Food collected
- Best combo
- Power-ups collected
- Active play time
- XP earned

The recap is saved for the active local account.

---

## 🧪 Hardware Diagnostics

JDAKE includes a built-in Hardware Diagnostics menu.

Available tests:

1. **Joystick Test** – Checks VRX, VRY and joystick button input.
2. **Display Test** – Checks the display using edition-specific visual tests.
3. **Storage Check** – Checks EEPROM readiness and read access without intentionally changing player save data.
4. **Memory Status** – Displays ESP32 heap information.

This system helps identify hardware and storage-related issues.

---

## 🚀 Custom Startup Screens

Players can customize the startup screen using five available designs.

| Startup Screen | Unlock Requirement |
|---|---|
| JDAKE Classic | Default |
| Neon Arcade | Player Level 3 |
| Retro Pixel | 5 achievements |
| Cosmic | Clear all 5 worlds |
| SZN-2 Special | Reach Season 2 ARCHNEMESIS |

Startup screen selections and unlocks are saved separately for each account.

---

# 🔧 Hardware Requirements

## Current Hardware – ESP32 Editions

- ESP32 Dev Module / ESP32-WROOM
- SSD1306 OLED or ST7789 TFT display
- HW-504 joystick
- Jumper wires
- USB data cable

## 🔌 OLED Edition Wiring

**Board: ESP32 Dev Module**

### SSD1306 OLED – GM009605V4.3

| OLED Pin | ESP32 Pin |
|---|---|
| GND | GND |
| VDD | 3.3V |
| SCK (SCL) | GPIO 21 |
| SDA | GPIO 23 |

OLED I²C initialization:

`Wire.begin(23, 21);`

### HW-504 Joystick

| Joystick Pin | ESP32 Pin |
|---|---|
| GND | GND |
| VCC | 3.3V |
| VRX | GPIO 34 |
| VRY | GPIO 35 |
| SW | GPIO 27 |

---

## 🔌 TFT Edition Wiring

**Board: ESP32 Dev Module**

### 1.9-inch ST7789 TFT – 170×320

| TFT Pin | ESP32 Pin |
|---|---|
| GND | GND |
| VCC | 3.3V |
| SCL (SPI Clock) | GPIO 18 |
| SDA (SPI MOSI) | GPIO 23 |
| RES | GPIO 25 |
| DC | GPIO 14 |
| CS | GPIO 13 |
| BLK | 3.3V |

### HW-504 Joystick

| Joystick Pin | ESP32 Pin |
|---|---|
| GND | GND |
| VCC | 3.3V |
| VRX | GPIO 34 |
| VRY | GPIO 35 |
| SW | GPIO 27 |

**Note:** The TFT uses SPI communication, not I²C. Its SCL and SDA labels correspond to SPI clock and MOSI.

**Electrical warning:** ESP32 GPIO pins are 3.3V only. Never apply 5V directly to an ESP32 GPIO pin.

---

# 📚 Software Libraries

### OLED Edition

- Wire
- EEPROM (ESP32 Arduino core)
- WiFi (ESP32 Arduino core)
- WebServer (ESP32 Arduino core)
- Adafruit GFX Library
- Adafruit SSD1306

### TFT Edition

- SPI
- EEPROM (ESP32 Arduino core)
- WiFi (ESP32 Arduino core)
- WebServer (ESP32 Arduino core)
- Adafruit GFX Library
- Adafruit ST7735 and ST7789 Library

---

# 🕹️ Legacy Hardware – Arduino Mega 2560

The Arduino Mega 2560 was used by earlier JDAKE versions, including the original OLED-based releases.

It remains documented for players using older versions.

**The Arduino Mega 2560 is not the target board for the V1.3+ ESP32 editions.**

## Legacy Hardware Requirements

- Arduino Mega 2560
- 128×64 SSD1306 OLED display
- HW-504 joystick
- Connecting wires

### Legacy OLED Wiring

| OLED Pin | Arduino Mega 2560 |
|---|---|
| GND | GND |
| VDD | 3.3V |
| SCK / SCL | Pin 21 |
| SDA | Pin 20 |

### Legacy Joystick Wiring

| Joystick Pin | Arduino Mega 2560 |
|---|---|
| GND | GND |
| VCC | 5V |
| VRX | A0 |
| VRY | A1 |
| SW | Pin 2 |

---

## 💾 Saving Progress

JDAKE uses non-volatile storage to save supported game data and customization progress.

Saved information includes:

- Account data
- Player XP and progression
- Achievements and rewards
- Skins and accessories
- Ranked progress and protection
- Ranked records and season information
- Startup screen preferences
- Eligible suspended runs and run recaps

The older Arduino Mega versions use the Mega's built-in EEPROM.

The ESP32 editions use EEPROM emulation with a 3072-byte allocation.

The OLED and TFT ESP32 editions maintain compatible account and progression save layouts.

**Important:** Progress is not automatically transferred between the Mega and ESP32 versions or between different ESP32 boards. Back up important progress before changing platforms or versions.

---

## 📦 Version History

### V1.1 ULTRA

- Major game feature collection.
- Multiple worlds and difficulty settings.
- Daily challenges and rewards.
- Up to 6 accounts.
- Achievements, medals and secret quests.
- Snake customization.
- EEPROM save system improvements.

### V1.2 ULTRA

- Ranked system improvements.
- New Boss Rush mode.
- OLED UI customization.
- Additional game refinements and fixes.

### V1.3 SZN-2

**ESP32 OLED and TFT Editions**

- ESP32 platform support.
- Separate OLED and TFT editions.
- Five game worlds.
- Abyssal Depths and Abyssal Leviathan.
- Five-stage Boss Rush.
- Champion Tournament Season 2.
- Seasonal progression and rewards.
- New Player Titles system.
- Ranked Record Book and archive support.
- Hardware Diagnostics.
- Five Custom Startup Screens.
- Boss attack variants and escalating attack phases.
- Player Showcase.
- Save & Resume.
- Run Recap.
- 1.9-inch ST7789 TFT colour interface.
- Colour-coded food and power-ups.
- Distinct world environments.
- Shield-specific visual effects.
- Display-specific rendering improvements.

### V1.4 ULTRA

**ESP32 OLED and TFT Editions**

- Six new game modes: Rival Snake, Blackout Mode, Enemy Wave (10 waves with Scout, Hunter, and Blocker AI), Infection Mode, Last Seconds, and Starvation Mode.
- Adaptive Boss AI that tracks player movement tendencies and counters dominant routes.
- On-demand Wi-Fi Local Account Leaderboard (`JDAKE-ARCADE` hotspot at `http://192.168.4.1`).
- Updated Ranked JRP decay timer to 2 hours (120 minutes) with a 15-minute warning for non-RTC ESP32 builds and safe EEPROM migration on boot.

---

## 🐛 Bug Reporting

Found a bug or unexpected behaviour?

Please report it through the repository's **Issues** section.

Include:

- Edition (OLED or TFT).
- Hardware used.
- Description of the problem.
- Steps to reproduce the issue.
- Screenshots or photos when applicable.

Clear bug reports help improve JDAKE.

---

## 🏆 JDAKE Community Hall of Fame

### 🐛 Bug Hunters

_No verified contributors yet._

### 💡 Idea Creators

_No verified contributors yet._

### 🤝 Community Helpers

_Recognized by the JDAKE developer._

---

## 👨‍💻 Developer

**Jaycharan Dheekshadh**

---

## ❤️ Thank You!

Thank you for checking out JDAKE Snake Game!

Have fun playing, exploring all five worlds, conquering all 11 game modes, defeating all five Boss Rush bosses and climbing the Ranked ladder.

**One game. Two display editions. Five worlds. Eleven modes. Endless challenges.**

🐍 **Welcome to JDAKE!**
