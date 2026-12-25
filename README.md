# ⚠️ COPYRIGHT & LICENSE NOTICE

## **THIS PROJECT IS PROTECTED BY COPYRIGHT LAW (GNU GPLv3).**

Any unauthorized copying, redistribution, modification without disclosing source code, relicensing under proprietary terms, or commercial exploitation of the game (**Mushrest**), its engine (**Atom**), or any of its components (`atmo.dll`, shaders, procedural generation code) in violation of the **GNU General Public License v3.0 (GPLv3)** is **strictly prohibited**.

### Consequences of Violation:

1. **Immediate Termination of Rights:** Any violation automatically revokes your license to use, modify, or distribute this software.

2. **DMCA Takedown:** Unauthorized repositories, builds, or commercial releases hosted on GitHub, Steam, Itch.io, or other platforms will be subject to immediate **DMCA takedown notices**.

3. **Account Suspension:** Repeat infringers face permanent account bans on hosting and distribution platforms under repeat infringer policies.

4. **Legal Liability:** Continued or commercial infringement may result in **civil compensation claims, administrative fines, or criminal liability** under applicable copyright laws.

# Mushrest — Powered by the Atom Engine (`v0.1.0-alpha`)

**Mushrest** is an atmospheric northern forest survival game built on **Atom**, a lightweight, custom 3D engine written in **Rust** (with `wgpu` and custom GLSL shaders). Built from scratch with zero external image assets, the engine generates an infinite, atmospheric woodland directly from code.

> **Status:** Early Alpha (`v0.1.0-alpha`) — actively developed while learning Rust and low-level graphics programming. Tested on Windows.

## ✨ Key Features (`v0.1.0-alpha`)

[![Devlog](https://img.shields.io/badge/DEVLOG-Read%20Updates-orange?style=for-the-badge)](./DEVLOG.md)

* **Infinite Procedural World:** Seed-based chunk generation (`seed 20261224`) rendering ~900+ trees simultaneously with terrain hills, rocks, and grass.

* **Modular Atmosphere (`atmo.dll`):** Dynamic lighting, variable fog density, exposure control, and sun/ambient color management separated into a dedicated dynamic library.

* **Custom GLSL Shaders:** Real-time lighting, atmospheric fog blending, tone mapping, and terrain shadows.

* **Procedural Assets & Details:** Custom bark textures, layered pine canopies, bare dead branches for natural silhouettes, and grounded long shadows.

* **Compact Codebase:** Core forest generation and rendering stabilized at ~1,000 lines of clean Rust code.

## 🎮 Controls

| Key | Action | 
| ----- | ----- | 
| `WASD` | Walk | 
| `Mouse` | Look around | 
| `Shift` | Run | 
| `Esc` | Release mouse cursor | 

## 🚀 Playing Mushrest (No Rust Required)

If you just want to play **Mushrest**, you don't need to install Rust or compile anything:

1. Go to the **Releases** page on this repository.

2. Download the latest archive (`.zip`).

3. Extract all files (make sure the `.exe` and `atmo.dll` stay in the same folder).

4. Run the `.exe` file.

## 🛠️ Building from Source (For Developers)

If you want to compile **Mushrest** and the **Atom** engine yourself, make sure you have [Rust](https://www.rust-lang.org/tools/install) installed.

```bash
# 1. Build the atmosphere library
cargo build -p atmo --release

# 2. Run Mushrest (Atom engine)
cargo run --release
```

## 🗺️ Roadmap

* [x] **`v0.1.0-alpha`** — Procedural forest, shadows, fog, `atmo.dll`, bark textures, bare branches.

* [ ] **`v1.0.0-beta`** — Core survival gameplay loop for **Mushrest**:

  * Mushroom foraging & inventory system

  * Tree chopping & chunk mesh rebuilding

  * Basic economy & selling station

  * Player home / cabin at world origin with upgrade stages

## 📄 License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)** — see the [LICENSE](LICENSE) file for the full legal text.
