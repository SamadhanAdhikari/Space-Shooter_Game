# 🚀 Galaxy Defender - Space Shooter Game

A classic arcade-style space shooter game built with Python and Pygame. Defend the galaxy against waves of alien invaders!

![Python](https://img.shields.io/badge/Python-3.6+-blue.svg)
![Pygame](https://img.shields.io/badge/Pygame-2.0+-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📋 Table of Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [How to Play](#how-to-play)
- [Game Mechanics](#game-mechanics)
- [Controls](#controls)
- [Power-ups](#power-ups)
- [Scoring System](#scoring-system)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- 🎮 Classic arcade-style gameplay
- 🌊 Progressive difficulty with endless waves
- 💎 Three unique power-up types
- 🛡️ Shield and health system
- 🎵 Background music and sound effects
- 📊 Score tracking system
- 🎨 Dynamic backgrounds that change with levels
- ⚡ Dual weapon system (bullets and lasers)
- 🏆 Increasing enemy waves and difficulty

## 🔧 Installation

### Prerequisites

- Python 3.6 or higher
- pip (Python package installer)

### Step 1: Clone or Download

Download the game files or clone the repository.

### Step 2: Install Dependencies

```bash
pip install pygame
```

Or use the requirements file:

```bash
pip install -r requirements.txt
```

### Step 3: Run the Game

```bash
python main.py
```

## 🎮 How to Play

### Starting the Game

Simply run `python main.py` from the game directory.

### Objective

- Destroy all enemy ships in each wave
- Survive as long as possible
- Achieve the highest score
- Collect power-ups to enhance your abilities

### Controls

| Key | Action |
|-----|--------|
| `←` / `A` | Move Left |
| `→` / `D` | Move Right |
| `SPACE` | Shoot (Bullets & Lasers) |
| `ESC` | Quit Game |

## 🎯 Game Mechanics

### Enemy Behavior

- Enemies move in formation across the screen
- They drop down when reaching screen edges
- Enemies fire bullets randomly at the player
- Movement speed increases with each level
- More enemies spawn in higher levels

### Player Ship

- Move horizontally at the bottom of the screen
- Can fire bullets and powerful lasers
- Has 3 lives at game start
- Can collect power-ups for temporary abilities

### Weapons

**Bullets:**
- Standard weapon
- Fired with spacebar
- Short cooldown between shots

**Lasers:**
- Powerful beam weapon
- Same spacebar to fire
- Slightly longer cooldown
- Can be doubled with power-up

## 💎 Power-ups

Power-ups randomly drop from destroyed enemies (20% chance).

| Power-up | Color | Effect | Duration |
|----------|-------|--------|----------|
| 💚 **Life** | Yellow | +1 Extra Life | Permanent |
| 🛡️ **Shield** | Green | Absorbs enemy bullets | 300 frames (~5 sec) |
| ⚡ **Double Laser** | Cyan | Fire two lasers at once | 300 frames (~5 sec) |

## 📊 Scoring System

| Action | Points |
|--------|--------|
| Destroy Enemy | 100 |
| Complete Wave | 500 |

**Tips for High Scores:**
- Don't miss any enemies
- Complete waves quickly
- Survive longer to reach higher levels
- Collect power-ups strategically

## 📁 Project Structure

```
space_shooter_game_fixed/
├── main.py              # Main game loop and logic
├── player.py            # Player ship class
├── enemy.py             # Enemy ship class
├── bullet.py            # Bullet and Laser classes
├── powerup.py           # Power-up system
├── game_object.py       # Base game object class
├── config.py            # Game configuration and constants
├── sounds.py            # Sound loading and management
├── utils.py             # Utility functions (collision, spawn)
├── requirements.txt     # Python dependencies
├── README.md            # This file
└── assets/
    ├── png/             # Image files
    │   ├── player.png
    │   ├── enemy.png
    │   ├── power_life.png
    │   ├── power_shield.png
    │   └── power_double.png
    └── sound/           # Audio files
        ├── bg_music.mp3
        ├── shoot.mp3
        ├── laser.mp3
        ├── enemy_hit.wav
        ├── player_hit.wav
        └── game_over.wav
```

## 📦 Requirements

- **Python**: 3.6+
- **Pygame**: 2.0+

Install all requirements:
```bash
pip install -r requirements.txt
```

## 🐛 Troubleshooting

### Game won't start

**Issue**: ModuleNotFoundError: No module named 'pygame'
```bash
# Solution:
pip install pygame
```

### No sound playing

**Issue**: Sound files not found
- Ensure the `assets/sound/` folder exists
- Verify all sound files are present
- Check file permissions

### Images not displaying

**Issue**: Image files not found
- Ensure the `assets/png/` folder exists
- Verify all image files are present
- Check the folder name is "assets" not "assest"

### Game runs slowly

**Issue**: Low frame rate
- Close other applications
- Reduce screen resolution in config.py
- Check `FPS` setting in config.py (default: 60)

## 🎨 Customization

You can customize the game by editing `config.py`:

```python
# Screen settings
WIDTH, HEIGHT = 800, 600    # Window size
FPS = 60                     # Frame rate

# Gameplay
PLAYER_SPEED = 5             # Player movement speed
BULLET_SPEED = 10            # Bullet velocity
ENEMY_SPEED = 1.2            # Enemy movement speed
ENEMY_FIRE_RATE = 0.005      # Enemy shooting frequency

# Colors
# Modify RGB values for different colors
```

## 🤝 Contributing

Contributions are welcome! Here are some ideas:

- Add new enemy types
- Create boss battles
- Implement difficulty settings
- Add more power-ups
- Improve graphics
- Add particle effects
- Create a menu system
- Add high score persistence

## 📝 License

This project is open source and available under the MIT License.

## 🎯 Future Enhancements

- [ ] Main menu and pause screen
- [ ] Multiple difficulty levels
- [ ] Boss enemies
- [ ] Persistent high score storage
- [ ] More weapon types
- [ ] Asteroid obstacles
- [ ] Player ship upgrades
- [ ] Achievement system
- [ ] Multiplayer mode

## 👏 Credits

- **Game Design**: Classic Space Invaders inspiration
- **Built with**: Python & Pygame
- **Sound Effects**: Game audio assets
- **Graphics**: Custom sprite designs

## 📞 Support

If you encounter any issues or have questions:

1. Check the Troubleshooting section
2. Review the requirements
3. Ensure all files are in the correct locations
4. Verify Python and Pygame versions

---

**Enjoy playing Galaxy Defender!** 🚀✨