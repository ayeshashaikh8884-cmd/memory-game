# 🧠 3D Memory Game — Flask + Three.js + Bootstrap

A browser-based memory (card-matching) game built with a **Flask** backend and a **Three.js**-rendered 3D game board, styled entirely with **Bootstrap 5** (no custom/internal CSS).

![Tech](https://img.shields.io/badge/Flask-Backend-000000)
![Tech](https://img.shields.io/badge/Three.js-3D%20Rendering-black)
![Tech](https://img.shields.io/badge/Bootstrap-5.3.3-purple)

---

## 📋 Features

- 4×4 grid of interactive 3D cards rendered on an HTML5 canvas via Three.js
- Click-to-flip card animation with smooth rotation tweening
- Match detection with live **Moves** and **Matches** counters
- Win detection with a Bootstrap modal summary and "Play Again" option
- Fully responsive layout using Bootstrap's grid and card components
- No inline or internal CSS — all styling comes from Bootstrap utility classes

---

## 🗂️ Project Structure

```
session2/
├── app.py                  # Flask application entry point
└── templates/
    └── index.html          # Game UI (Bootstrap) + Three.js game logic
```

---

## ⚙️ Requirements

- Python 3.8+
- Flask
- A modern browser with WebGL support (Chrome, Firefox, Edge, Safari)

---

## 🚀 Getting Started

1. **Clone or copy the project files** into a folder named `session2`, preserving the structure above.

2. **Install dependencies:**
   ```bash
   pip install flask
   ```

3. **Run the app:**
   ```bash
   cd session2
   python app.py
   ```

4. **Open your browser** and navigate to:
   ```
   http://127.0.0.1:5000/
   ```

---

## 🎮 How to Play

1. The board starts with all 16 cards face-down (marked with `?`).
2. Click any card to flip it and reveal a fruit emoji symbol.
3. Click a second card to try to find its match.
   - ✅ **Match:** both cards stay face-up (marked green).
   - ❌ **No match:** both cards flip back face-down after a short delay.
4. Keep matching pairs until all 8 pairs are found.
5. When the board is fully matched, a **"You Won!"** modal appears showing your total move count.
6. Click **Restart** (in the card header) or **Play Again** (in the win modal) to shuffle and start a new game.

---

## 🧩 Tech Overview

| Layer          | Technology                          |
|----------------|--------------------------------------|
| Backend        | Flask (serves the single HTML page) |
| Frontend UI    | Bootstrap 5.3.3 (CDN)               |
| 3D Rendering   | Three.js r128 (CDN)                 |
| Game Logic     | Vanilla JavaScript (embedded in `index.html`) |
| Card Textures  | Dynamically generated via HTML5 Canvas → `THREE.CanvasTexture` |

---

## 🛠️ Customization Ideas

- Change `ROWS` / `COLS` in the script to build larger or smaller boards (must keep an even number of cards).
- Swap the `SYMBOLS` array for different emoji, letters, or numbers.
- Replace `MeshStandardMaterial` colors to reskin the card back/front.
- Add a timer alongside the moves counter for a speed-run mode.

---

## 📄 License

This project is provided as a demo/learning example and is free to use, modify, and extend.
