# 🐍 JDAKE Snake Game

Welcome to **JDAKE Snake Game!**

JDAKE is a feature-packed hardware-based Snake game developed by **Jaycharan Dheekshadh**.

The project originally started with the **Arduino Mega 2560 and SSD1306 OLED display** and has now expanded to the ESP32 platform with two separately maintained display editions.

Any bugs or issues? Report them in the **Issues** section!

---

## 🎮 Features

- Multiple difficulty levels
- 5 game modes
- 4 unique game worlds
- World bosses and boss battles
- Boss Rush mode
- Champion Tournament (Ranked)
- 20 ranked levels
- Season-based ranked progression
- Player accounts (up to 6 accounts)
- Achievements and survival medals
- Daily challenges and rewards
- Snake skins and accessories
- Secret quests
- Player Titles
- Player XP and level progression
- Ranked protection and inactivity decay
- Statistics and progress tracking
- EEPROM-compatible save system
- Display themes and customization
- Tutorial and settings menus

---

## 🖥️ Supported Editions

JDAKE V1.3 SZN-2 supports two separate ESP32 display editions.

### 1. OLED Edition

- ESP32 Dev Module
- 128×64 SSD1306 OLED display
- HW-504 joystick
- Monochrome OLED interface
- OLED-specific display rendering and themes

### 2. TFT Edition

- ESP32 Dev Module
- 1.9-inch ST7789 TFT display
- 170×320 resolution
- HW-504 joystick
- Full-colour graphics
- Colour-coded standard, mid and premium food
- Distinct power-up colours
- World-specific visual environments
- Shield-specific protective barrier around the snake's head

**Important:** The OLED and TFT editions are maintained separately. Each has its own sketch, display driver, wiring configuration and interface.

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

JDAKE features four unique worlds:

1. **Jungle Ruins** – Explore the ancient jungle.
2. **Desert** – Survive the scorching desert.
3. **Neon City** – Enter a futuristic neon environment.
4. **Space** – Take the snake beyond Earth!

Each world features its own environment, obstacles and boss encounters.

---

## 🎮 Game Modes

JDAKE includes five game modes:

- **Normal Mode** – Classic Snake gameplay.
- **World Mode** – Explore worlds, overcome obstacles and defeat bosses.
- **Endless Mode** – Continue playing and aim for high scores.
- **Champion Tournament** – Compete through the ranked progression system.
- **Boss Rush** – Challenge all four world bosses in a continuous sequence.

---

## 🏆 Ranked System

The Champion Tournament features a competitive progression system using JRP (JDAKE Ranked Points).

- 20 ranked levels
- Rank promotion and demotion
- Rank-specific icons and animations
- Ranked protection through the JRP Shield
- Ranked inactivity and Elo decay
- Seasonal progression and rewards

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

Some cosmetic items are connected to achievements, progression requirements and daily challenges.

---

## 📅 Daily Challenges

Daily challenges provide new objectives for players to complete.

Completing tasks can unlock temporary cosmetic rewards and special skins.

---

## 👤 Accounts

JDAKE supports up to **6 local player accounts**.

Each account has its own supported progression and saved data.

Account features include:

- Sign up and log in
- Display name management
- Password management
- Individual player progression
- Saved XP, achievements and cosmetics
- Account-specific Player Titles

---

# 🔧 Hardware Requirements

## Current Hardware – ESP32 Editions

- ESP32 Dev Module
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

### HW-504 Joystick

| Joystick Pin | ESP32 Pin |
|---|---|
| GND | GND |
| VCC | 3.3V |
| VRX | GPIO 34 |
| VRY | GPIO 35 |
| SW | GPIO 27 |

OLED I²C initialization:

`Wire.begin(23, 21);`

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

**Note:** The TFT uses SPI communication, not I²C.

---

# 🕹️ Legacy Hardware – Arduino Mega 2560

The Arduino Mega 2560 was used by earlier JDAKE versions, including the original OLED-based releases.

It remains documented for players using older versions.

**The Arduino Mega 2560 is not the target board for the V1.3 SZN-2 ESP32 editions.**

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
- Display settings and themes

The older Arduino Mega versions use the Mega's built-in EEPROM.

The ESP32 editions use EEPROM-compatible storage.

**Important:** Progress is not automatically transferred between the Mega and ESP32 versions or between different save layouts. Back up important progress before changing platforms or versions.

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

**Planned Release: December 6, 2026**

- ESP32 platform support.
- Separate OLED and TFT editions.
- Champion Tournament Season 2.
- Seasonal progression and rewards.
- New Player Titles system.
- 1.9-inch ST7789 TFT colour interface.
- Colour-coded food and power-ups.
- Distinct world environments.
- Shield-specific visual effects.
- Display-specific rendering improvements.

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

Have fun playing, exploring the worlds, completing challenges and climbing the ranked ladder.

**One game. Two display editions. Endless challenges.**

🐍 **Welcome to JDAKE!**
