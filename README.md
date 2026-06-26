# 🧠 Memory Card Game

> Classic card matching game with flip animations, timer, move counter, and difficulty levels. Beat your best score across 4 themes and 4 difficulty modes!

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## ✨ Features

- 🃏 **Card Matching** — Flip two cards to find matching pairs
- ⏱ **Timer** — Track how fast you complete the board
- 🔄 **Move Counter** — Fewer moves = better score
- ⭐ **Star Rating** — 1-3 stars based on performance
- 🎯 **4 Difficulty Levels** — Easy (4×3), Medium (4×4), Hard (6×4), Expert (6×5)
- 🎨 **4 Card Themes** — Emoji, Animals, Food, Flags
- 🏆 **Best Scores** — Saved per difficulty in localStorage
- ✨ **Animations** — Smooth 3D card flip, match pulse, wrong shake
- 🎉 **Win Celebration** — Overlay with stats and star rating
- 📱 **Responsive** — Works on all screen sizes
- 🚀 **Zero Dependencies** — Single HTML file

## 🚀 Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/memory-card-game.git
cd memory-card-game
start index.html    # Windows
open index.html     # macOS
xdg-open index.html # Linux
```

## 📂 Project Structure

```
memory-card-game/
├── index.html      # Complete game
└── README.md       # This file
```

## 🎮 How to Play

1. **Pick difficulty** — Easy / Medium / Hard / Expert
2. **Choose theme** — Emoji / Animals / Food / Flags
3. **Click cards** — Flip two cards to check for a match
4. **Match all pairs** — Complete the board to win!
5. **Beat your score** — Fewer moves + faster time = better stars

## 🎯 Difficulty Levels

| Level | Grid | Pairs | Total Cards |
|-------|------|-------|-------------|
| 🌱 Easy | 4×3 | 6 | 12 |
| 🌿 Medium | 4×4 | 8 | 16 |
| 🌳 Hard | 6×4 | 12 | 24 |
| 🔥 Expert | 6×5 | 15 | 30 |

## ⭐ Star Rating

| Stars | Criteria |
|-------|----------|
| ⭐⭐⭐ | Moves ≤ 1.5× pairs (near perfect) |
| ⭐⭐ | Moves ≤ 2.2× pairs (good) |
| ⭐ | Moves > 2.2× pairs (keep practicing) |

## 🛠 Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — 3D transforms, grid, animations
- **Vanilla JS** — Game logic, timer, localStorage
- **localStorage** — Best scores persist across sessions

## 📜 License

MIT — Free to use, modify, and distribute.

---

Built with ❤️ for the [Xiaomi MiMo 100T Creator Program](https://100t.xiaomimimo.com/)
