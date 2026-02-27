# Stopwatch-App-# ⏱️ Stopwatch App

A beautifully designed, high-precision **Stopwatch** built with pure **HTML, CSS & JavaScript** — no frameworks, no dependencies. Just open and time anything.

![HTML5](https://img.shields.io/badge/HTML5-CSS3-JavaScript-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![No Dependencies](https://img.shields.io/badge/dependencies-none-orange)

---

## 🎯 Live Demo

Just open `stopwatch.html` in any modern browser — no server needed.

---

## ✨ Features

### Core Timer
- ⏱️ **Millisecond precision** — updates every 10ms for ultra-smooth display
- 🕐 **Hours support** — automatically scales past 59:59
- ▶️ **Start / Stop** — toggle with one click or press `Space`
- 🔄 **Reset** — clears everything back to 00:00:00.000

### Lap Tracking
- 📋 **Record laps** while the timer is running
- 🟢 **Best lap** automatically highlighted in green
- 🔴 **Slowest lap** automatically highlighted in red
- 📊 Newest laps appear at the top of the list
- 🔢 Each lap shows its **split time**

### Visual Feedback
- 🔴 **Animated LED indicator** — pulses red when running
- 🟡 **Amber LED** — shows paused state
- ⚫ **Blinking colon** — stops blinking when timer is paused
- 🎨 Display brightens to full white when running

### Keyboard Shortcuts
| Key | Action |
|-----|--------|
| `Space` | Start / Stop |
| `L` | Record Lap |
| `R` | Reset |

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/your-username/stopwatch.git

# Open the app
open stopwatch.html
```

Or simply **double-click** `stopwatch.html` — no build step required.

---

## 🎨 Design

Built with a bold **industrial / utilitarian dark aesthetic**:

- **Typography:** Bebas Neue (display) + Share Tech Mono (body) via Google Fonts
- **Style:** Dark panel, corner screw details, ruled track lines, tactile button shadows
- **Colors:** Near-black `#1a1714` · Warm cream text · Red accent `#d63c2f`
- **Animations:** Blinking colon, LED pulse, lap slide-in animation

---

## 🧰 Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Structure & layout |
| CSS3 | Animations, custom properties, Grid/Flexbox |
| Vanilla JavaScript | Timer logic, lap tracking, DOM updates |
| `performance.now()` | High-resolution timing for precision |
| Google Fonts | Bebas Neue + Share Tech Mono typography |

---

## 📁 File Structure

```
stopwatch/
└── stopwatch.html   # Single self-contained file
└── README.md
```

Everything — HTML, CSS, and JavaScript — lives in **one file**. No build tools, no npm, no config.

---

## 🕹️ How to Use

1. Click **START** or press `Space` to begin timing
2. Press **LAP** or `L` to record a split time while running
3. Click **STOP** or press `Space` again to pause
4. Press **START** again to resume from where you left off
5. Click **RESET** or press `R` to clear everything
6. View **lap history** — best and worst laps are color-highlighted

---

## ⏱️ Timer Display Format

```
HH : MM : SS . ms

00 : 00 : 00 . 000   →  Stopped / Reset
01 : 23 : 45 . 670   →  1 hour, 23 min, 45.67 sec
```

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

> Built with ❤️ using pure HTML, CSS & JavaScript.
