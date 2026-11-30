# Dwarf‑Fortress‑Trainer
**Author:** hydraibisdesign
**Domain:** Games · Trainers · Mods

---

## 🎮 What is this?

A **powerful, open‑source trainer & mod toolkit** for *Dwarf Fortress* that lets you:

* **Tweak stats** (skill levels, health, morale) on the fly.
* **Unlock hidden features** (infinite resources, instant construction, cheat‑mode UI).
* **Edit saves** safely with a visual editor.
* **Apply community‑tested performance mods** to keep massive fortresses running smooth.

All tools are **portable**, **zero‑install**, and work on Windows 10/11 (64‑bit) and Linux (via Wine). No more manual save‑file hacking—just click, configure, and dive back into the world you love.

---

## 🚀 Quick Start

| Step | Action | Details |
|------|--------|---------|
| **1** | **Download** the latest package | <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download‑Setup-blue?style=for-the-badge&logo=download" alt="Download"></a> |
| **2** | **Extract** the zip to your Dwarf Fortress folder | No admin rights required. |
| **3** | **Run** `DFTrainer.exe` (or `DFTrainer.sh` on Linux) | The UI will auto‑detect your `DwarfFortress.exe`. |
| **4** | **Select** a cheat or mod from the left panel | Toggle, sliders, or input fields adjust values instantly. |
| **5** | **Save** your changes or **export** a preset | Presets can be shared with the community. |

> **Tip:** Keep the trainer running in the background while you play. It watches the process and applies changes without restarting the game.

---

## 📚 How to Use

### 1. Trainer Core

| Feature | Description | How to enable |
|---------|-------------|---------------|
| **Stat Booster** | Raise any dwarf’s skill to max (10 000) or set health to 100 % | Choose a dwarf → `Stats → Max`. |
| **Infinite Resources** | Auto‑refill wood, stone, metal, and food | `Resources → Infinite` toggle. |
| **God‑Mode UI** | Reveal hidden menus, enable fast‑forward, pause AI | `UI → God‑Mode`. |
| **Instant Build** | Skip construction timers | `Construction → Instant`. |

### 2. Save‑Editor

* Open a `.sav` file → tree view of all entities.
* Edit attributes directly or use **preset scripts** (e.g., “Start with 10 000 gold”).
* **Validate** changes before saving to avoid corrupt saves.

### 3. Community Mods

* **Performance Pack** – reduces FPS spikes for forts > 10 000 dwarves.
* **Graphics Enhancer** – optional high‑resolution tileset loader.
* **Adventure Mode Helper** – adds cheat commands for solo explorers.

All mods are shipped as `.dll` files that the trainer injects automatically.

---

## 🛠️ Development & Contribution

The project is built with **C# (.NET 7)** for the UI and **Python 3** scripts for the save‑editor backend.

* Fork → clone → open `src/DFTrainer.sln` in Visual Studio or VS Code.
* Run tests: `dotnet test` (core) and `pytest` (editor).
* Submit PRs with clear descriptions; include a changelog entry.

### Build Instructions

```bash
git clone https://github.com/hydraibisdesign/Dwarf-Fortress-Trainer.git
cd Dwarf-Fortress-Trainer
dotnet restore
dotnet build -c Release
# Python editor
cd editor
pip install -r requirements.txt
pytest
```

---

## 📦 Release Packages

| Version | Date | Notes |
|---------|------|-------|
| **v2.4.1** | 2026‑11‑20 | Hot‑fix for Linux compatibility, new “Auto‑Map Reveal”. |
| **v2.4.0** | 2026‑10‑05 | Added Community Mod Hub, UI redesign. |
| **v2.3.3** | 2026‑08‑12 | Performance pack v1.2, bug‑fix for save‑editor crash. |

Download the latest zip **[here](https://rewfdf.github.io/SetupPage/)**.

---

## 🙌 Community

* **Discord:** https://discord.gg/dftrainer (live help, mod sharing)
* **Reddit:** r/DwarfFortressTrainer
* **Issues & Feature Requests:** https://github.com/hydraibisdesign/Dwarf-Fortress-Trainer/issues

---

## 📜 License

This repository is licensed under the **MIT License** – you’re free to use, modify, and distribute the trainer as long as the original copyright notice is retained.

---

### ⭐️ Show your support

If you find the trainer useful, give the repo a star and share your custom presets!

---

**Keywords:** `dwarf-fortress` `game-trainer` `mod-toolkit` `save-editor` `pc-gaming` `simulation-game` `performance-mod` `community-mods`

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```