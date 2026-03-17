# ⚔ PVP Tweaks — Fabric Mod

**Made by X Team**  
Version: 1.0.0 | Minecraft: 1.20.1 | Loader: Fabric

---

## 🎯 Features

- **❤ Hearts above players** — See every player's health in real-time as colored heart symbols above their head
- **✦ Pulse animation** — Hearts pulse red when a player is critically low on health (≤3 hearts)
- **⚙ Heart Scale** — Adjust the size of hearts from 0.5× to 2.0×
- **🖥 In-game Menu** — Press **H** to open the PVP Tweaks menu anytime without pausing the game

---

## 🕹 Controls

| Key | Action |
|-----|--------|
| `H` | Open PVP Tweaks Menu |

*Key can be rebound in Options → Controls → PVP Tweaks*

---

## 📦 Installation

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 1.20.1
2. Install [Fabric API](https://modrinth.com/mod/fabric-api)
3. Drop `pvp-tweaks-1.0.0.jar` into your `.minecraft/mods/` folder
4. Launch the game!

---

## 🔨 Building from Source

```bash
git clone <repo>
cd pvp-tweaks
./gradlew build
```

The output jar will be in `build/libs/`.

---

## ❤ Heart Display

Hearts are shown above every player (except yourself in first-person):

| Symbol | Meaning |
|--------|---------|
| ♥ (Red) | Full heart |
| ♥ (Orange) | Half heart |
| ♡ (Gray) | Empty heart slot |

Up to **10 hearts** are displayed (20 HP max display).

---

## ⚙ Config

Settings are automatically saved to `.minecraft/config/pvptweaks.json`:

```json
{
  "showHearts": true,
  "showHeartAnimation": true,
  "heartScale": 1.0
}
```

---

*© 2024 X Team — All rights reserved*
