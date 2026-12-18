# Technical Documentation: Mahesa VS Dosen (UNNES Edition)

> Full game documentation. For a quick summary and how to play, see the [README](../README.md).

**A 2D semi-pixel endless runner built with HTML5 Canvas and vanilla JavaScript (no libraries and no frameworks).**
The player controls a UNNES student who runs toward a Bachelor's degree while avoiding campus obstacles and facing
the examiner lecturer, **Prof. Damar**.

This document explains the whole game, from its goals, how to run it, gameplay mechanics, and development process
to code structure and testing, so that a reviewing lecturer can evaluate the work thoroughly.

---

## 1. Game Summary

| Item | Description |
|---|---|
| Title | Mahesa VS Dosen (Campus Endless Runner) |
| Genre | 2D endless runner (side scrolling) |
| Technology | HTML5 Canvas, JavaScript (ES6), CSS3, Web Audio, LocalStorage |
| Platform | Desktop and mobile browsers (Chrome, Edge, Firefox, Safari) |
| Logical resolution | 1280 x 720 pixels (automatically scales to the screen size, including retina screens) |
| Theme | Campus life at Universitas Negeri Semarang (UNNES) |
| Goal | Run as far as possible: 500 m = 1 semester, 8 semesters (4,000 m) = graduate with a Bachelor's degree |

### Playable characters

| Name | Shop price | Description |
|---|---|---|
| **Arka** | Free | Main character, owned from the start |
| **Zia** | 150 coins | Student organization member |
| **Devan** | 250 coins | Laid-back boarding-house student |
| **Keysa** | 450 coins | Blonde-haired female student |
| **Prof. Damar** | - | Examiner lecturer (boss), not a playable character |

Every character has its own set of images: run, jump, slide, hurt, riding the Shuttle, and flying the airplane.

---

## 2. How to Run

1. Extract the ZIP file (or clone the repository).
2. **Easiest way:** double-click `index.html` and open it with Chrome, Edge, or Firefox.
3. **Recommended way:** open the folder in Visual Studio Code, install the *Live Server* extension, then choose
   *Open with Live Server*. With a server, sound effects use Web Audio and play without delay. When the game is
   opened directly from a file, it automatically falls back to HTMLAudio.
4. **On a phone:** run Live Server on a laptop, then open `http://LAPTOP-IP:5500` from a phone connected to the
   same Wi-Fi network.

Note: browsers block sound until the user interacts with the page. Background music is attempted from the poster
screen (the browser tab icon uses the game's title image) and starts as soon as the first click, touch, or key
press happens.

---

## 3. Controls

| Action | Keyboard | Mouse / Touch |
|---|---|---|
| Jump | Space / W / Up Arrow (hold = higher) | Click / tap |
| Double jump | Press jump again in the air | Tap again |
| Slide | S / Down Arrow | Swipe down |
| Summon Shuttle | Q / Shift | Tap the key icon on screen |
| Airplane | Hold Space / W / Up = climb, S / Down = dive | Hold the screen = climb, swipe down = descend |
| Fast fall | Slide while in the air | Swipe down while in the air |
| Pause | P or Esc | Pause button |
| Mute / Fullscreen | M / F | On-screen buttons |
| Retry / Back to menu (on game over) | R / Q | On-screen buttons |
| Debug (hitboxes and FPS) | F3 | - |

---

## 4. Game Flow

1. **Poster screen.** The game poster appears immediately, background music starts, and the **PLAY** button appears
   once all assets are loaded.
2. **Main menu.** Shows the selected character, coins, and the Play, Settings, Challenges (daily challenges),
   Stats, Shop, and Tutorial buttons. The sky color in the menu follows the device clock (morning, noon, evening,
   night).
3. **Countdown** 3-2-1, then the game starts.
4. **Game over** happens when the character hits an obstacle without protection. The result screen shows distance,
   coins, the high score, and the Retry, Shop, and Menu buttons.
5. **Graduation** happens when the player reaches the 8th semester (4,000 m).

---

## 5. Game Mechanics

### 5.1 Speed and score
Running speed increases with distance according to this formula:

```
v = V_BASE + min( floor(Score / 100) * V_STEP , V_BONUS_MAX )
```

The unit of v is pixels per frame at 60 FPS. The starting value is 9.2 px/frame, it increases by 0.20 for every
100 m, and the bonus is capped at 8.0. The score is the distance traveled in meters (1 m = 40 world pixels).
Every 500 m, the **semester** indicator goes up by one.

### 5.2 Character movement
The character is controlled by a *state machine* with the states `RUN`, `AIR`, `SLIDE`, and `HURT`.

- **Variable jump:** a single tap gives a short jump (about 165 px), and holding the button gives a higher jump (about 210 px).
- **Double jump:** a second jump in the air, accompanied by a spin animation.
- **Jump buffer:** a jump press made just before landing is still accepted (0.12 seconds), which keeps the controls responsive.
- **Slide:** a single press slides for 0.5 seconds, and holding extends it up to 1.1 seconds. Used to pass under hanging obstacles.
- **Fast fall:** pressing down in the air makes the character fall faster.
- **Hitboxes** are made smaller than the sprites so that collisions feel fair.

### 5.3 Obstacles
| Obstacle | How to handle it |
|---|---|
| FT cat, cardboard box, crate, road barrier, traffic cone, sitting FT monkey | Jump |
| Running FT monkey (approaches with extra speed) | Jump |
| Hanging FT monkey | Slide (cannot be jumped over) |
| Dense rows of 3-5 obstacles | Double jump |

("FT" stands for Fakultas Teknik, the Faculty of Engineering.)

Obstacle patterns are generated automatically from the jump physics (the air range is computed from `JUMP_V` and
`GRAVITY`), so a layout can always be cleared. The difficulty rises at 80, 250, and 500 m (`TIER_SCORES`):
obstacles become denser and more varied.

### 5.4 Coins
Coins are arranged in arcs above obstacles so the player is guided to jump. Coins collected in a row produce
increasingly higher notes. Coins are saved in LocalStorage and spent in the Shop on characters and upgrades.

### 5.5 Power-ups
| Power-up | Effect | Duration |
|---|---|---|
| **Helmet** | Shield, absorbs 1 collision | Until used |
| **Coffee** | Magnet, pulls in nearby coins | 6 seconds |
| **Key** | Stored, then used to summon the **UNNES Shuttle** | Shuttle lasts 12 seconds |
| **Laser Pen** | Automatically shoots obstacles ahead (auto-aim) | 8 seconds |

The Laser Pen has an on-screen timer and is not drawn near the character. Every destroyed obstacle gives 1 bonus coin.

### 5.6 UNNES Shuttle
The Shuttle withstands **3 collisions** (the same number as the airplane's hearts). The first and second hits only
damage it and make it smoke (the wheels keep spinning), and the third hit destroys the Shuttle but the player
survives. While riding the Shuttle, the player can still double jump and slide.

### 5.7 Eduwisata Airplane
An airplane ramp appears every 1,500 m. The airplane flies for 18 seconds and has **3 hearts**, and the player must
avoid thunderclouds, eagles, and drones while collecting coin formations. **Drones fire laser bullets one at a
time:** the drone's muzzle glows briefly, then a single red bullet flies toward the airplane's position. A volley
consists of 3 shots about 0.5 seconds apart, after which the drone pauses. The airplane must change altitude to dodge
each bullet, and a shield absorbs one shot. A completed flight gives a coin bonus.

### 5.8 Boss: Prof. Damar
Prof. Damar appears periodically based on **running time** (a 65-second interval), not distance, so the pacing
stays balanced when speed increases.

1. A siren sounds, the screen dims, Prof. Damar enters from the right, the camera zooms in to 120%, and the music
   switches to the boss track.
2. Prof. Damar throws **Surprise Assignments** (on the ground, dodge by jumping) and **Revision Folders** (at head
   height, dodge by sliding).
3. A **flash drive** appears on the running path. If collected, the flash drive is automatically thrown back at
   Prof. Damar (*counter attack*).
4. When the boss's HP runs out, Prof. Damar is defeated, the player receives bonus coins, and the camera and music
   return to normal.

**Boss difficulty increases with every encounter** (the `Boss.diff()` function):

| Aspect | Change per encounter |
|---|---|
| Boss HP | +1 (maximum 10) |
| Throw interval | Shorter (minimum 0.8 seconds) |
| Projectile speed | Increases (up to +200) |
| Attack pattern | Consecutive throws, then three at once from the 3rd encounter |
| Flash drive | Appears in the air more often (requires jumping) |
| Boss movement | Starts swaying from the 2nd encounter |
| Running speed | Up by 30 px/second (maximum 780) |
| Coin reward | Increases by 10 coins |

### 5.9 Sky and time of day
The sky cycles through **morning, noon, evening, and night**. In the game, one phase lasts 500 m, and in the menu it
follows the device clock. At night, the **moon and stars are drawn on the same layer as the clouds**, so they move
together (parallax 0.2x). Tinting uses a plain transparent overlay without blend modes to keep it lightweight.

### 5.10 Shop, Daily Challenges, and Stats
- **Shop:** buy characters and upgrade the duration level of Magnet, Shuttle, Airplane, and Pen (levels 1-5; costs 120, 200, 320, 480 coins).
- **Daily challenges:** 3 new challenges every day (easy, medium, hard), chosen from the device date using a
  *seeded random* generator, so every player gets the same challenges on the same day. Rewards are coins.
- **Stats:** number of games, total distance, total coins, bosses defeated, and more.
- **Settings:** music, sound effects, screen vibration, hints, fullscreen, and data reset.
- All data is stored in **LocalStorage** (key `kampusRush.v1`). Old data is automatically migrated to the new character names.

### 5.11 Audio
- Background music: `bgm_home` (poster and menu), `bgm_normal` (gameplay), `bgm_boss` (fighting Prof. Damar), with smooth crossfades.
- Sound effects: jump, double jump, landing, slide, coin, power-up, collision, shuttle, airplane, throw, warning, victory, and defeat.
- Music volume drops while paused or on game over.

---

## 6. Development Process

The game was developed in stages across several *sprints*:

| Sprint | Focus |
|---|---|
| 1 | Game engine (*game loop*), controls, jump and slide physics, 4-layer parallax |
| 2 | Obstacles, automatic patterns, coins, score, difficulty tiers |
| 3 | Power-ups, UNNES Shuttle, Eduwisata Airplane |
| 4 | Lecturer boss, flash drive counter attack, Shop |
| 5 | New interface (poster, menu, settings), 4 characters, Laser Pen, daily challenges, stats |
| 6 | Fixes: background music from the poster screen, new poster, new defeat sound, moon and stars joining the parallax, character renaming, performance optimization, unified code style |

Technical steps applied:

1. **Design.** Defining the theme, goals, speed formula, and screen flow.
2. **Assets.** Character, obstacle, background, and icon images were made in pixel-art style, then cropped, had
   their backgrounds cleaned, and were named using the convention `<character>_<action>_<number>` (for example
   `arka_run_0`). The list of all images is recorded in `js/manifest.js`.
3. **Game engine.** A single *game loop* based on `requestAnimationFrame` with a time step (*delta time*) so speed is the same on every device.
4. **Interface.** All buttons and panels are drawn directly on the canvas. Button positions are recorded every frame for click and touch detection.
5. **Testing.** Repeatedly tested in browsers with automated scenarios (poster screen, menu, shop, playing, boss,
   shuttle, night time, game over), checking that there are no JavaScript errors and that the frame rate stays around 60 FPS.

### Performance optimization
- Each background layer is redrawn **once** onto an offscreen canvas, so every frame only needs a single one-to-one `drawImage`.
- Stars and the moon are created once on their own canvas instead of being redrawn every frame.
- Noon, evening, and night tinting uses a plain transparent overlay instead of the `color` or `multiply` blend modes, which are heavy on some browsers.
- Objects (particles, bullets, obstacles) that leave the screen are discarded immediately.

---

## 7. Project Structure

```
webgame-project-rega/
|- index.html
|- README.md
|- css/style.css
|- assets/
|   |- sprites/   character, obstacle, item, and effect images (PNG)
|   |- images/    backgrounds (sky, buildings, trees, road) and poster.jpg
|   `- audio/     background music and sound effects
`- js/
    |- manifest.js    list of sprites and backgrounds (auto-generated)
    |- config.js      game constants and LocalStorage persistence (Store)
    |- chars.js       character data and selection
    |- missions.js    daily challenges and stats
    |- assets.js      image loader and sprite drawing functions
    |- audio.js       sound effects and music (Sound)
    |- input.js       keyboard, mouse, touch, swipe
    |- particles.js   dust, explosions, coin sparkle, floating text
    |- player.js      character state machine
    |- world.js       4-layer parallax, day cycle, moon and stars
    |- obstacle.js    obstacle patterns, coins, hitboxes, collisions
    |- powerup.js     helmet, magnet, key, Shuttle
    |- plane.js       Eduwisata Airplane and sky obstacles
    |- boss.js        Prof. Damar, projectiles, flash drive
    |- gun.js         Laser Pen (auto-fire)
    |- procart.js     icons drawn through code
    |- ui.js          interface components, HUD, pause, game over
    |- ui_screens.js  poster, menu, settings, challenges, stats, shop, tutorial
    `- main.js        game loop, state machine, input to game, boot
```

### Code style
Code and comments follow the example given by the lecturer: 4-space indentation, simple procedural-style
functions, sections divided by `///////` banners with an `END` closing line, and short comments written in Indonesian.

### Script loading order
Scripts are loaded in order from `index.html` without ES modules, so the game can be opened directly from a file (`file://`).

---

## 8. Quick Settings (js/config.js)

| Constant | Purpose |
|---|---|
| `V_BASE`, `V_STEP`, `V_BONUS_MAX` | Running speed |
| `JUMP_V`, `JUMP_MIN_H`, `DOUBLE_JUMP_V`, `GRAVITY` | Jump height and feel |
| `SLIDE_MIN`, `SLIDE_MAX` | Slide duration |
| `TIER_SCORES` | Score thresholds for difficulty tiers |
| `MAGNET_TIME`, `SHUTTLE_TIME`, `PLANE_TIME`, `GUN_TIME` | Power-up durations |
| `SHUTTLE_HP`, `PLANE_HP` | Vehicle durability |
| `BOSS_HP`, `BOSS_SPEED`, `BOSS_GAP_SECONDS`, `BOSS_REWARD` | Boss settings |
| `UPGRADE_COST`, `CHARS` | Shop prices and character list |

---

## 9. Credits and Notes

- All images, music, and sound effects are assets prepared specifically for this assignment. Assets were obtained
  through the *OpenGameArt* website, and some were created and processed by the developer using generative AI.
  See [CREDITS.md](CREDITS.md) for source and license details.
- The program code is written in vanilla JavaScript with no external libraries. The font used is *Press Start 2P*,
  stored in the assets folder.
- Development was carried out by the developer (Rega) as the concept designer and decision maker, assisted by
  Claude (Anthropic) as the main programming assistant, Antigravity (Google) as a supporting programming assistant,
  and Gemini (Google) with Nano Banana 2 and Nano Banana 3 image-generation technology for image assets.
