<img width="951" height="758" alt="image" src="https://github.com/user-attachments/assets/e7619ad8-0806-4bb5-9b7a-c58c5b36f207" /># ⛏️ PyCraft — A Minecraft-Style Voxel Game in Python

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)
![Panda3D](https://img.shields.io/badge/Engine-Panda3D-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

A Minecraft-inspired sandbox game written in **Python** using the **[Panda3D](https://www.panda3d.org/)** 3D engine. Explore a blocky voxel world, break blocks, and place them to build your own creations.

> 🔧 **Note:** Replace `PyCraft` and `your-username` throughout this file with your actual project name and GitHub username.

---

## 📸 Screenshots
<img src="image_2026-12-07-220726910.png" alt="Basic minecraft game" width="400" />

---

## ✨ Features

- 🌍 Voxel-based 3D world made of blocks
- 🧱 Place and break blocks
- 🎮 First-person camera with mouse look
- 🏃 Smooth WASD movement
- 🎨 Textured block types (grass, dirt, stone, wood, etc.)
- ⚡ Built on Panda3D for fast, hardware-accelerated rendering

<!-- Edit this list to match what your game actually does -->

---

## 🧰 Requirements

- **Python** 3.9 or newer
- **Panda3D** 1.10 or newer
- A GPU with OpenGL support

---

## 🚀 Installation

**1. Clone the repository**

```bash
git clone https://github.com/your-username/PyCraft.git
cd PyCraft
```

**2. (Recommended) Create a virtual environment**

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

Or install Panda3D directly:

```bash
pip install panda3d
```

---

## ▶️ Running the Game

```bash
python main.py
```

---

## 🎮 Controls

| Key / Input        | Action                  |
|--------------------|-------------------------|
| `W` `A` `S` `D`    | Move                    |
| `Mouse`            | Look around             |
| `Space`            | Jump / Fly up           |
| `Left Shift`       | Sneak / Fly down        |
| `Left Click`       | Break block             |
| `Right Click`      | Place block             |
| `1` – `9`          | Select block type       |
| `Esc`              | Pause / Release mouse   |

<!-- Update these to match your actual key bindings -->

---

## 📁 Project Structure

```
PyCraft/
├── main.py              # Entry point
├── requirements.txt     # Python dependencies
├── game/
│   ├── world.py         # World and chunk generation
│   ├── block.py         # Block types and definitions
│   ├── player.py        # Player movement and camera
│   └── utils.py         # Helper functions
├── assets/
│   ├── textures/        # Block textures
│   └── models/          # 3D models
├── screenshots/         # README images
└── README.md
```

<!-- Adjust to match your real folder layout -->

---

## 🛠️ How It Works

- **Rendering:** Panda3D handles the scene graph, camera, lighting, and rendering.
- **World:** The world is divided into chunks of blocks, generated procedurally.
- **Interaction:** Ray casting detects which block the player is looking at for breaking and placing.

---

## 🗺️ Roadmap

- [x] Basic world rendering
- [x] Player movement and camera
- [x] Block placing and breaking
- [ ] Procedural terrain (noise-based)
- [ ] Save / load worlds
- [ ] Inventory system
- [ ] Day / night cycle
- [ ] Sound effects and music
- [ ] Multiplayer support

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 🐛 Troubleshooting

**`ModuleNotFoundError: No module named 'direct'` / `panda3d`**
Make sure Panda3D is installed in the same environment you're running the game from: `pip install panda3d`.

**Black screen or crash on startup**
Update your graphics drivers and confirm your GPU supports OpenGL 3.0+.

**Low FPS**
Reduce the render distance in the config or close other GPU-heavy applications.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Panda3D](https://www.panda3d.org/) — the 3D engine powering this project
- [Minecraft](https://www.minecraft.net/) by Mojang Studios — the inspiration for this game
- This project is an independent fan creation and is **not affiliated with Mojang or Microsoft**.

---

⭐ If you like this project, give it a star on GitHub!
