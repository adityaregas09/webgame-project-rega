<div align="center">

# 🎓 Mahesa VS Dosen

**Campus Endless Runner — UNNES Edition**

A 2D semi-pixel endless runner built with vanilla JavaScript and HTML5 Canvas, with no libraries and no frameworks.

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License](https://img.shields.io/badge/license-MIT%20(code)-blue)

![Mahesa VS Dosen title screen](docs/screenshots/tampilan-awal.webp)

</div>

---

## About the Game

You control a UNNES (Universitas Negeri Semarang) student running toward a **Bachelor's degree**. Dodge campus
obstacles, collect coins, and face the examiner lecturer **Prof. Damar**, who throws surprise assignments and
revision folders at you.

- **500 m = 1 semester**, and **8 semesters (4,000 m) = graduation**
- 4 playable characters, each with run, jump, slide, hurt, shuttle, and airplane animations
- Runs in desktop and mobile browsers with no installation

> The in-game text is in Indonesian, since the game is themed around an Indonesian university. All repository
> documentation is in English.

## Features

| Feature | Description |
|---|---|
| Responsive controls | Variable-height jump, double jump, jump buffer, slide, and fast fall |
| Procedural obstacles | Patterns are generated from the jump physics, so every layout is always passable |
| Power-ups | Helmet (shield), Coffee (coin magnet), Key (summons the UNNES Shuttle), Laser Pen (auto-aim) |
| Eduwisata Airplane | A flying stage with 3 lives, thunderclouds, eagles, and laser-firing drones |
| Boss: Prof. Damar | Difficulty rises with every encounter, plus a flash drive *counter-attack* mechanic |
| Shop and upgrades | Buy characters and upgrade power-up durations (levels 1-5) |
| Daily challenges | 3 challenges per day using a seeded random generator, identical for every player |
| Stats and saves | Progress is stored in LocalStorage |
| Day/night cycle | The sky changes between morning, noon, evening, and night, with parallax moon and stars |
| Audio | Background music with crossfades and sound effects, built on the Web Audio API |

## Screenshots

| Main menu | Gameplay |
|---|---|
| ![Main menu](docs/screenshots/menu-utama.webp) | ![Gameplay](docs/screenshots/gameplay.webp) |
| **Boss: Prof. Damar** | **UNNES Shuttle** |
| ![Boss fight](docs/screenshots/boss-gameplay.webp) | ![Shuttle](docs/screenshots/shuttle-gameplay.webp) |
| **Eduwisata Airplane** | **On mobile** |
| ![Airplane stage](docs/screenshots/eduwisata-gameplay.webp) | ![Mobile](docs/screenshots/hp-gameplay.webp) |

## Getting Started

**Play online (GitHub Pages):** once Pages is enabled, the game is available at
`https://adityaregas09.github.io/webgame-project-rega/`

**Run locally:**

```bash
git clone https://github.com/adityaregas09/webgame-project-rega.git
cd webgame-project-rega
```

Then choose one of the following:

1. Double-click `index.html` (easiest), or
2. Open the folder in VS Code, install the **Live Server** extension, and choose *Open with Live Server*
   (recommended, audio plays more smoothly), or
3. Start a simple server with `python -m http.server 8000` and open `http://localhost:8000`

**On a phone:** run a server on your laptop, then open `http://YOUR-LAPTOP-IP:PORT` from a phone on the same Wi-Fi network.

## Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Jump | Space / W / Up Arrow (hold = higher) | Click / tap |
| Double jump | Press jump again in the air | Tap again |
| Slide | S / Down Arrow | Swipe down |
| Summon Shuttle | Q / Shift | Tap the key icon |
| Pause | P / Esc | Pause button |
| Mute / Fullscreen | M / F | On-screen buttons |

The full list of controls is in the [documentation](docs/DOCUMENTATION.md#3-controls).

## Tech Stack

- **HTML5 Canvas** for all rendering, including the user interface
- **Vanilla ES6 JavaScript**, with no framework and no ES modules (runs directly from `file://`)
- **Game loop** based on `requestAnimationFrame` with delta time
- **State machines** for the player, the boss, and screen flow
- **Optimization:** parallax backgrounds are rendered once to an offscreen canvas, and off-screen objects are removed immediately
- **Web Audio API** with an HTMLAudio fallback, and **LocalStorage** for persistence

## Project Structure

```
webgame-project-rega/
├── index.html
├── css/style.css
├── js/               # game code (config, player, obstacle, boss, ui, main, etc.)
├── assets/
│   ├── sprites/      # characters, obstacles, items, effects
│   ├── images/       # backgrounds, icons, poster
│   ├── audio/        # music and sound effects
│   └── fonts/        # Press Start 2P
└── docs/
    ├── DOCUMENTATION.md   # full technical documentation
    ├── CREDITS.md         # asset sources and licenses
    └── screenshots/
```

A description of every module, the speed formula, the boss mechanics, and the sprint-by-sprint development
process is in **[docs/DOCUMENTATION.md](docs/DOCUMENTATION.md)**.

## Author

**Aditya Rega Safi'i**, Computer Engineering student at Universitas Negeri Semarang.
GitHub: [@adityaregas09](https://github.com/adityaregas09)

Development was assisted by Claude (Anthropic) and Antigravity (Google) as programming assistants, and by Gemini
(Google) for part of the image assets. The concept and design decisions were made by the author.

## License

- **Source code** (`index.html`, `css/`, `js/`) is released under the [MIT License](LICENSE).
- **Assets** (images, audio, and fonts in `assets/`) are **not covered** by the MIT license and remain under the
  licenses of their respective sources. Details are in [docs/CREDITS.md](docs/CREDITS.md).

> This project was made for learning and portfolio purposes. The name and visual elements of UNNES are used as a
> theme, and this project is **not officially affiliated** with Universitas Negeri Semarang.
