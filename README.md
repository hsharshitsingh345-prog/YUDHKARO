# ⚔️ YUDHKARO — 3D Political Satire Fighting Game

[![WebGL](https://img.shields.io/badge/WebGL-60%2B%20FPS-brightgreen?style=for-the-badge&logo=webgl)](https://hsharshitsingh345-prog.github.io/YUDHKARO/)
[![Three.js](https://img.shields.io/badge/Engine-Three.js-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://hsharshitsingh345-prog.github.io/YUDHKARO/)

> **YUDHKARO** is a high-performance 3D browser-based satire fighting game featuring parody politicians, authentic stages, Hindi voice lines, cinematic super moves, and the **Custom Neta Photo Uploader** that lets you turn anyone's photo into a playable 3D character.

🎮 **[Play Live On GitHub Pages](https://hsharshitsingh345-prog.github.io/YUDHKARO/)**

---

## 🌟 Key Features

### 📸 1. Custom Neta Creator (Photo Upload)
- **Turn Anyone Into A Fighter**: Upload any portrait photo (yourself, friend, or celebrity).
- **3D Face Texture Mapping**: Automatically applies the face onto the 3D model in real time.
- **Custom Name & Super Move**: Set your fighter's name, political party/faction, and signature finisher.
- **Choose 3D Archetype**: Select body animations and moves from Modi, Rahul, Yogi, Trump, Dhruv, Putin, or Melodi.
- **Play As (1P) or Fight Against (CPU)**.

### 🥊 2. 18-Character Authentic Satire Roster
- **Characters**: Narendra Modi, Rahul Gandhi, Yogi Adityanath, Mamata Banerjee (Didi), Nitin Gadkari, Amit Shah, Lalu Prasad Yadav, Dhruv Rathee, Donald Trump, Mahatma Gandhi (Mbapu), Ravish Kumar, Akhilesh Yadav, Thalapathy Vijay.
- **Bosses (All Unlocked)**: Vladimir Putin, Giorgia Meloni, Kim Jong Un, Adolf Hitler, Queen Elizabeth.

### 🏛️ 3. Dynamic Desi Stages & HUD
- **Stages**: Sansad Bhawan (Parliament), Jantar Mantar, Desi Sadak.
- **TV Newsdesk Ticker**: Live satirical commentary and breaking news tickers during the battle.
- **The Daily Jumla**: Satirical post-match newspaper report with custom headlines and photos.
- **Chai Break ☕**: Pause menu with instant graphics quality switcher (Auto / High / Battery Saver).

### ⚡ 4. High-Performance WebGL Engine
- 60–120 FPS fluid rendering with hardware-accelerated Draco 3D mesh compression.
- 4K and Retina display high-DPI scaling (`Math.min(window.devicePixelRatio, 2)`).
- Full touch controls for mobile landscape play.

---

## 🕹️ Controls Guide

| Action | Keyboard Controls | Touch Controls |
| :--- | :--- | :--- |
| **Move Left / Right** | `A` / `D` or `←` / `→` | Virtual Joystick |
| **Jump** | `W` or `↑` | Tap Stick Up |
| **Crouch** | `S` or `↓` | Tap Stick Down |
| **Block** | Hold Back | Hold Stick Back |
| **Punch** | `J` | Tap **PUNCH** |
| **Kick** | `K` | Tap **KICK** |
| **Grab** | `I` or `J + K` | Tap **GRAB** |
| **Super Move** | `L` or `Space` | Tap **SUPER** (when Shakti is full) |
| **Super Style** | `O` | Tap **SUPER 2** |
| **Pause** | `Esc` | Tap **II** button |
| **Music / Sound Toggle** | `M` (Music) / `N` (Sound) | Settings ⚙️ menu |

### 💥 Specials & Combos
- **Specials**: `→J` (Forward Punch), `→K` (Forward Kick), `↓K` (Low Sweep Trip).
- **Combos**: `J, J, J` · `J, J, K` · `J, K, K` · `K, K` · `↓J, J` · `↓J, K`.

---

## 🚀 Running Locally

```bash
# 1. Clone the repository
git clone https://github.com/hsharshitsingh345-prog/YUDHKARO.git
cd YUDHKARO

# 2. Run the production server
node server.js
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 📦 Project Structure

```
YUDHKARO/
├── index.html        # Production game UI, HUD newsdesk, & Custom Neta Creator
├── server.js         # Production Node.js static HTTP server with range streaming
├── package.json      # NPM start configuration
├── sw.js             # Service worker for offline asset caching
├── assets/           # Main JS engine, 3D Draco WASM decoders, CSS & SFX
├── faces/            # HD portrait portraits for all 18 characters
├── fonts/            # Bebas Neue & Teko game typography
└── models/           # 3D GLTF character rigs, props & mobile-lean variants
```

---

## ⚖️ Disclaimer
*YUDHKARO is a parody and political satire created purely for entertainment, humor, and social commentary. It is not affiliated with or endorsed by any political figure, party, or government entity.*
