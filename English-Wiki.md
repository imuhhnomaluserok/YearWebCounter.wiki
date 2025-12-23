# 🕓 Year_countdownB6.2-Fixed — Wiki

## Overview
**Year_countdownB6.2-Fixed** is an all-in-one web application that combines:
- a New Year countdown,
- mini-games,
- a local music player,
- a calculator,
- and a full achievement system.

The app runs completely offline and works in any modern web browser.  
Developed by **GPT_Code**  
Special Thanks: **Claude**

---

## 🎯 Features
| Category | Description |
|-----------|-------------|
| ⏰ Countdown | Displays real-time remaining days/hours/minutes/seconds to any year. Shows “🎉 Happy New Year!” when time reaches zero. |
| 🎮 Game Center | Includes 4 built-in games: Clicker, 2048, Minesweeper, and Flappy Bird. |
| 🧮 Calculator | Lightweight on-screen calculator. Unlocks an achievement on first successful calculation. |
| 🎵 Music Player | Supports MP3, WAV, and OGG playback directly from your local device. |
| 🏆 Achievements | Unlock trophies for completing milestones with glowing toast notifications and PS4/Minecraft-style sounds. |
| ⚙️ Settings | Change language, adjust volume, toggle dark theme, and delete all data safely with confirmation. |

---

## 🚀 How to Use
1. Download or clone the repository.  
2. Open `Year_countdownB6.2-Fixed.html` in your browser.  
3. Click once to enable sound playback (browser restriction).  
4. Use the top navigation bar to switch between Countdown, Games, Calculator, Music, Achievements, and Settings.

💾 **To reset all data:**  
Go to **Settings → Delete All Data**.  
A warning dialog will appear before deletion.

---

## 🎮 Game Information

| Game | Description |
|------|--------------|
| 🖱 Clicker Game | Click repeatedly to earn points. Unlock hidden achievements at 100, 1,000, and 10,000 clicks. |
| 🧩 2048 | Merge tiles with arrow keys. Simplified 4×4 version. |
| 💣 Minesweeper | 5×5 grid with 5 mines. Restart automatically on explosion. |
| 🐦 Flappy Bird | Press the Space key to fly and avoid green pipes. |

---

## ⚙️ Settings Menu
- **Dark Theme:** toggle for light/dark appearance (planned).  
- **Volume Slider:** adjust all in-game and system sounds.  
- **Delete All Data:** removes all localStorage data including achievements and settings.  

---

## 🏆 Achievements System
Achievements are automatically saved in LocalStorage.  
Each unlocked trophy triggers a toast notification and sound effect.  
Secret achievements are hidden until unlocked.

Example unlocks:
- First countdown → 🏆 “First Countdown”
- First music playback → 🏆 “Played Music”
- Clicker milestones (100, 1000, 10000 clicks)

---

## 🔧 Technical Notes
- **Language Support:** English / Japanese  
- **Storage:** LocalStorage (no cloud required)  
- **Audio:** Web Audio API (browser generated)  
- **License:** MIT  
- **File:** Single-file HTML (no dependencies)  

---

## 💬 Credits
Coded By:Chat gpt
special Thanks:Claude AI