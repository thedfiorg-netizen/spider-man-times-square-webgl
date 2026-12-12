# spider-man-times-square-webgl
Modular 3D WebGL Spider-Man engine featuring momentum pendulum physics, Spider-Sense combat AI, and a procedural Times Square NYC replica built with Three.js.
# 🕷️ Spider-Man: Times Square — Modular 3D WebGL Engine

![Three.js](https://img.shields.io/badge/Three.js-r128-black?logo=threedotjs)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022_Modules-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Mobile_Web_%7C_Desktop-success)

A zero-dependency, modular **Three.js** 3D action engine implementing momentum-driven pendulum web-swinging, procedural Manhattan architecture, Spider-Sense combat AI, and dual-thumb mobile touch controls.

---

## 🏗️ Codebase Architecture

```text
spider-man-times-square-webgl/
├── index.html                      # Entry shell, HUD overlay & mobile touch controls
├── ARCHITECTURE.md                 # Physics solver math, AI state machines & shader notes
├── styles/
│   └── main.css                    # Safe-area mobile HUD & comic popup styling
└── src/
    ├── main.js                     # Fixed-step simulation loop & 3-Act campaign state machine
    ├── core/
    │   ├── Renderer.js             # WebGLRenderer pipeline, dusk lighting & exponential fog
    │   ├── InputManager.js         # Unified dual-thumb virtual joystick & keyboard mapper
    │   └── CameraRig.js            # Velocity-reactive FOV & chase camera interpolation
    ├── physics/
    │   ├── SwingPhysics.js         # Distance-constraint pendulum solver & dive conversion
    │   └── AnchorScanner.js        # Forward-cone building ledge scoring & web-target selector
    ├── entities/
    │   ├── SpiderMan.js            # Procedural LatheGeometry rig & dynamic swing kinematics
    │   ├── Suits.js                # PBR material configs & Iron Spider mechanical waldo legs
    │   ├── Enemy.js                # Fisk Enforcers, Shock Drones & Spider-Sense telegraphing
    │   ├── ArmoredTruck.js         # 7th Ave convoy pursuit, plasma mines & roof-boarding logic
    │   └── BossVanguard.js         # One Times Square rooftop boss AI & shockwave phases
    ├── world/
    │   ├── TimesSquareBuilder.js   # Broadway/7th Ave bowtie layout, One Times Square, TKTS, NASDAQ
    │   ├── ProceduralTextures.js   # Offscreen <canvas> PBR micro-weave bump maps & LED signs
    │   └── TrafficSystem.js        # NYC yellow cabs & street steam vents
    └── ui/
        ├── HudController.js        # Health/Focus meters, crime radar & Suit Tech Lab modal
        └── ComicFX.js              # 3D world-space comic onomatopoeia sprites
