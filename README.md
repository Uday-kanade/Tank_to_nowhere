# 🛡️ Tank to Nowhere (`Tank_to_nowwhere`)

![Tank to Nowhere Gameplay](banner.png)

A fast-paced, single-file 3D low-poly arcade armored warfare game built with **Three.js** and the **Web Audio API**. Command a battle tank across a golden-hour island battlefield, survive escalating waves of armored units and drones, and upgrade your war machine in the Armor Garage.

> **🚀 Live Demo:** [**Play Tank to Nowhere Here**](https://uday-kanade.github.io/Tank_to_nowhere/)

## ✨ Features

* **3D Low-Poly Island Battlefield:** Procedurally generated rolling terrain, coastal waters, faceted pine trees, boulders, and drifting clouds lit by a golden-hour sky dome.
* **Diverse Enemy AI:** Face off against flanking **Scout Tanks**, armored **Heavy Tanks**, radar-locking **AT Turret Bunkers**, and hovering **Attack Drones**.
* **Tactical Arsenal:** Fire a 120mm main cannon with splash damage, lock-on guided **ATGM missiles**, a rapid-fire **coaxial machine gun**, **smoke countermeasures** to break enemy missile locks, and **allied airstrikes**.
* **Armor Garage & Upgrades:** Earn Credits (`CR`) from destroying enemies and clearing waves to upgrade 6 systems: *Turbo Engine, 120mm Cannon, Auto-Loader, Composite Armor, ATGM Launcher,* and *Smoke & Support*.
* **Full Tactical HUD:** Includes a live rotating radar, 3D-projected target lock brackets with distance and health bars, a curved speedometer arc, hull integrity segments, and a **Sniper Camera** mode.
* **Procedural Web Audio:** Synthesized cannon blasts, machine gun fire, missile launches, radar lock-on beeps, and explosions with zero external audio files required.
* **Desktop & Mobile Ready:** Supports full keyboard/mouse controls as well as an on-screen virtual thumbstick and radial tactical buttons for touch devices.

## 🎮 Controls

| Action | Desktop Controls | Mobile / Touch |
| :--- | :--- | :--- |
| **Drive & Aim** | `W` `A` `S` `D` or Arrow Keys | Bottom-Left Virtual Thumbstick |
| **120mm Main Cannon** | `Left Click` or `Space` | `GUN` Button |
| **Guided ATGM Missile** | `Right Click` or `E` | `MSL` Button |
| **Coaxial Machine Gun** | Hold `Q` | Hold `MG` Button |
| **Turbo Boost** | Hold `Shift` | Hold `TB` Button |
| **Smoke Countermeasures** | `F` | `SMK` Button |
| **Allied Airstrike** | `R` | `ALLY` Button |
| **Toggle Sniper Camera** | `C` | `CAM` Button |
| **Open / Close Garage** | `G` | `GARAGE` Button (Top-Right) |
| **Mute / Unmute Audio** | `M` | Speaker Icon (Top-Right) |

## 🛠️ Tech Stack

* **HTML5 & CSS3** — Responsive tactical HUD & modal UI
* **Vanilla JavaScript (ES6+)** — Game loop, physics, AI, and state management
* **Three.js (r128)** — 3D WebGL low-poly rendering via CDN
* **Web Audio API** — Procedural sound synthesis
* **LocalStorage** — Persistent high-score tracking

## 🚀 How to Run Locally

Because the entire game is self-contained in a single HTML file, no build step or local server is required:

1. Clone or download this repository:
   ```bash
   git clone https://github.com/uday-kanade/Tank_to_nowhere.git
   ```
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. Click **CLICK TO DEPLOY** and defend the island!